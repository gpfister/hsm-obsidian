---
title: "ADR-0037: Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback"
status: Accepted
date: 2026-12-19
tags:
  - adr
  - architecture
  - kernel
  - udev
  - cli
  - gphsm
  - serial
  - yocto
references:
  - "[[Specification/Fix tty.hsm Permissions and Raw-Device TTY Compatibility|Technical Specification: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]"
  - "[[Plan/Fix tty.hsm Permissions and Raw-Device TTY Compatibility Implementation Plan|Implementation Plan: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]"
  - "[[investigations/2026-12-19 - tty.hsm Permission Denied and Raw Character-Device ENOTTY|Investigation: Permission denied Opening /dev/tty.hsm* on Yocto Appliance]]"
  - "[[Architecture/07 - Air-Gapped RPi HSM OS Architecture|Air-Gapped RPi HSM OS Architecture]]"
  - "[[00 - Index|Vault Index]]"
---

# ADR-0037: Kernel `.devnode` Permissions, Scoped `udev` Rules, and Raw Character-Device Serial Fallback

## Context & Problem Statement

Running `gphsm` commands (`gphsm device status`, `gphsm device reset`) as the unprivileged appliance operator `hsmutil` on the Yocto-powered Raspberry Pi appliance failed immediately when opening `/dev/tty.hsm<ble_address><port>`:

```text
Error: failed to open serial port /dev/tty.hsmF7820A1E3B160: Permission denied
```

Root-cause investigation identified two coupled defects:

1. **Primary Cause (`0600` `devtmpfs` node & unapplied `udev` rule)**:
   - [`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c#L303) created `hsm_class` via `class_create(DRIVER_NAME)` without assigning a `.devnode` callback. As a result, `devtmpfs` created `/dev/tty.hsm*` with default `0600` (`crw-------`) `root:root` permissions.
   - [`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules#L1-L5) lacked explicit `ACTION` and `SUBSYSTEM` scoping and failed to apply on the live Yocto appliance (`udevadm info` showed `USEC_INITIALIZED` with no `DEVLINKS` and no `TAGS`).
2. **Secondary / Latent Cause (`ENOTTY` on raw `cdev` nodes)**:
   - Even when `0660` permissions allow `open(2)` to succeed, [`OpenAT()`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/at_transport.go#L42-L59) uses `go.bug.st/serial`, which issues TTY termios and modem-control `ioctl`s (`TCGETS`, `TCSETS`, `TIOCEXCL`, `TCFLSH`, `TCSBRK`) and `select()`.
   - Because `hsm_fops` in [`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c#L161-L171) registered a raw character device (`cdev`) without `.unlocked_ioctl` or `.poll`, `TCGETS` fails with `ENOTTY` (`inappropriate ioctl for device`).

---

## Decision

Adopt a **defense-in-depth** architecture across both `hsm-yocto-offgrid-rpi` (`nrf52840-hsm-kmod`) and `hsm-cli`:

### 1. Kernel Driver `.devnode` Default Permissions (`hsm-yocto-offgrid-rpi`)
- Define `hsm_devnode` (with `LINUX_VERSION_CODE >= KERNEL_VERSION(6, 2, 0)` `const struct device *` signature guard) setting `*mode = 0660;` and assign `hsm_class->devnode = hsm_devnode;` immediately after `class_create(DRIVER_NAME)` succeeds.
- Guarantees `devtmpfs` creates `/dev/tty.hsm*` with `0660` (`crw-rw----`, never `0666`) even if `udev` is delayed or misses an early-boot event.

### 2. Explicit `udev` Rule Scoping (`hsm-yocto-offgrid-rpi`)
- Scope [`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules) with explicit `ACTION=="add|change"` and `SUBSYSTEM=="nrf52840_hsm"` for `GROUP="dialout", MODE="0660", TAG+="systemd"` and `SYMLINK+="tty.hsm"`.

### 3. Kernel Driver TTY `ioctl` & `.poll` Compatibility (`hsm-yocto-offgrid-rpi`)
- Extend `struct hsm_port` with a cached `struct ktermios termios` protected by `port->lock`.
- Implement `.unlocked_ioctl` (`hsm_ioctl`) handling `TCGETS`/`TCSETS`/`TCSETSW`/`TCSETSF`, `TIOCMGET`/`TIOCMSET`/`TIOCMBIS`/`TIOCMBIC`, `TIOCEXCL`/`TIOCNXCL`, `TCFLSH`, `TCSBRK`, and `FIONREAD` using safe `copy_from_user`/`copy_to_user` (returning `-EFAULT` on bad pointers and `-ENOTTY` for unknown commands).
- Implement `.poll` (`hsm_poll`) returning `EPOLLIN | EPOLLRDNORM | EPOLLOUT | EPOLLWRNORM` when connected (`port && port->udev`) or `EPOLLERR | EPOLLHUP` on disconnect.

### 4. Raw Character-Device Fallback in `hsm-cli` (`hsm-cli`)
- Abstract `SerialATTransport.port` behind an internal `serialPort` interface (`Read`, `Write`, `Close`, `ResetInputBuffer`, `SetReadTimeout`).
- Keep `go.bug.st/serial` as the primary path for standard TTYs (`/dev/ttyACM*`, `/dev/cu.usbmodem*`) and virtual mock PTYs (`/tmp/mock-hsm-pty`).
- Fall back to a `rawFilePort` adapter (`os.OpenFile(portPath, os.O_RDWR, 0)`) when `serial.Open()` fails with `ENOTTY` / `InvalidSerialPort` (e.g., against an older kernel module lacking `.unlocked_ioctl`), using `SetReadDeadline` with `unix.Poll` fallback when `os.ErrNoDeadline` is returned.
- Never mask `EACCES` / `os.ErrPermission` errors.

```mermaid
flowchart TD
    A["gphsm OpenAT(portPath)"] --> B["serial.Open(portPath, mode)"]
    B -->|Success| C["Standard TTY / PTY Transport"]
    B -->|EACCES / EPERM| D["Return Permission Error Immediately"]
    B -->|ENOTTY / InvalidSerialPort| E["openRawDevice(portPath) via os.OpenFile(O_RDWR)"]
    E --> F["rawFilePort (SetReadDeadline + unix.Poll fallback)"]
```

---

## Consequences

- **Positive**:
  - Eliminates both `0600` `Permission denied` and `ENOTTY` failures with defense-in-depth at kernel `devtmpfs`, `udev`, and host CLI layers.
  - Preserves strict `0660` (`root:dialout`) security posture with no `setuid` binaries or world-writable device nodes.
  - Maintains 100% compatibility with existing mock PTY integration tests and `CGO_ENABLED=0` cross-platform builds (via `raw_port_unix.go` / `raw_port_windows.go` build tags).
- **Trade-offs**:
  - Requires rebuilding `nrf52840-hsm-kmod` (Yocto image / RAUC bundle) and `gphsm-arm64` for target hardware rollout.
  - `hsm_ioctl` provides stubbed termios/modem-line semantics rather than converting the USB bulk driver into a full `tty_driver` subsystem.
