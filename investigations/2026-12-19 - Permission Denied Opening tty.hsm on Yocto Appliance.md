---
title: "Issue Assessment: Permission denied Opening /dev/tty.hsmF7820A1E3B160 on Yocto Appliance"
tags:
  - investigation
  - issue-assessment
  - yocto
  - kernel-module
  - udev
  - nrf52840-hsm-kmod
  - hsm-cli
  - gphsm
  - hsmutil
  - serial
created: 2026-12-19
status: Approved / Ready for Implementation
severity: High
investigation_id: e8d5c6a5-394e-477d-8d26-6b297ab63e39
affected_components:
  - hsm-yocto-offgrid-rpi (nrf52840-hsm-kmod)
  - hsm-cli
related_architecture:
  - "[[Architecture/07 - Air-Gapped RPi HSM OS Architecture|Air-Gapped RPi HSM OS Architecture]]"
related_docs:
  - "[[Development/CLI Reference|CLI Reference]]"
---

# Issue Assessment: `Permission denied` Opening `/dev/tty.hsmF7820A1E3B160` on Yocto Appliance

> [!IMPORTANT]
> **Approved Assessment**: Root cause diagnosed across `nrf52840-hsm-kmod` (`hsm-yocto-offgrid-rpi`) and `hsm-cli` (`gphsm`). Recommended remediation (Option A) addresses both the `0600` device node permissions (`devtmpfs` `.devnode` + `udev` rule) and the latent `ENOTTY` incompatibility between raw `cdev` nodes and `go.bug.st/serial`.

## 1. Summary & Observed Behavior

When running `gphsm device reset` (or `gphsm device status`) as operator `hsmutil` on the Yocto-powered Raspberry Pi appliance, the CLI fails before issuing any AT command:

```text
Error: failed to open serial port /dev/tty.hsmF7820A1E3B160: Permission denied
```

Live diagnostics on the Yocto device confirmed:
- `id` shows `hsmutil` is a member of `dialout`.
- `/dev` is mounted as `devtmpfs` without `nodev` (`devtmpfs /dev/ devtmpfs rw,relatime,size=81196k,nr_inodes=20299,mode=755 0 0`).
- `ls -ln /dev/tty.hsm*` shows **`crw-------`** (`0600`) on the device node(s), and a direct bash `O_RDWR` open (`exec 3<>/dev/tty.hsmF7820A1E3B160`) fails with `Permission denied`.
- `udevadm info /dev/tty.hsmF7820A1E3B160` reports `USEC_INITIALIZED=1288586092`, with **no `DEVLINKS`** (`/dev/tty.hsm`) and **no `TAGS`** (`:systemd:`).

---

## 2. Root Cause Analysis

### Primary Root Cause: `/dev/tty.hsm*` Retains `0600` (`crw-------`) Permissions Because `99-nrf52840-hsm.rules` Did Not Apply

1. **Kernel driver relies solely on `udev` for node permissions**:
   In [nrf52840_hsm.c](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c#L303), `nrf52840_hsm_init()` calls `class_create(DRIVER_NAME)` without setting a `.devnode` callback on `hsm_class`, and [hsm_probe()](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c#L242-L244) creates `/dev/tty.hsm<ble_address><port_index>` via `device_create()`. Consequently, `devtmpfs` creates the character device node with default `0600` (`crw-------`) permissions.
2. **Udev rule did not apply on the live device**:
   [99-nrf52840-hsm.rules](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules#L1-L5) is intended to set `GROUP="dialout", MODE="0660", TAG+="systemd"` and `SYMLINK+="tty.hsm"`. Although the rule is present in the built rootfs (`hsm-image-prod-raspberrypi0-2w-64.rootfs.tar.bz2`), `udevadm info` on the live device shows `USEC_INITIALIZED` with **neither `DEVLINKS` nor `TAGS`**, and `ls -ln` shows **`crw-------` (`0600`)**.
3. **Why `gphsm` reports `Permission denied`**:
   In [unlock.go](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/ui/cli/unlock.go#L241), `newResetCmd()` calls [getATClient()](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/ui/cli/root.go#L73-L94), which discovers `/dev/tty.hsmF7820A1E3B160` via [scanHSMDevNodes()](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/discovery.go#L124-L166) and calls [OpenAT()](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/at_transport.go#L42-L58). Inside `go.bug.st/serial@v1.8.0` (`serial_unix.go:215-221`), `unix.Open(portName, unix.O_RDWR|unix.O_NOCTTY|unix.O_NDELAY, 0)` fails with `EACCES` because `hsmutil` (non-root) cannot open a `0600` (`crw-------`) root-owned device node.

### Secondary / Latent Root Cause: `nrf52840_hsm.c` Lacks TTY `ioctl` / `poll` Support Required by `go.bug.st/serial`

Even after `0660` permissions allow `unix.Open()` to succeed, `go.bug.st/serial` (`serial_unix.go:232-280`) immediately executes TTY termios and modem-control `ioctl`s (`TCGETS`, `TCSETS`, `TIOCEXCL`, `TCFLSH`, `TCSBRK`) and uses `select()` in `Read()`. Because [hsm_fops](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c#L161-L171) is a raw `cdev` without `.unlocked_ioctl` or `.poll` (and not a `tty_driver`), `TCGETS` will fail with `ENOTTY` (`inappropriate ioctl for device`).

```mermaid
flowchart TD
    A["gphsm device reset (as hsmutil)"] --> B["scanHSMDevNodes() finds /dev/tty.hsmF7820A1E3B160"]
    B --> C["OpenAT() -> go.bug.st/serial unix.Open(O_RDWR)"]
    C --> D{"Device node mode?"}
    D -- "0600 root:root (udev rule missed + no .devnode)" --> E["EACCES: Permission denied"]
    D -- "0660 root:dialout (fixed)" --> F["serial_unix.go executes TCGETS ioctl"]
    F --> G{"Raw cdev or TTY driver?"}
    G -- "Raw cdev without .unlocked_ioctl" --> H["ENOTTY: inappropriate ioctl for device"]
    G -- "Raw open in hsm-cli OR TTY driver/ioctls" --> I["AT communication succeeds"]
```

---

## 3. Proposed Solutions

### Option A: Fix Both Kernel Driver Permissions (`.devnode`) + Udev Rule AND Add Raw-Char / TTY Compatibility (Recommended)

1. **`hsm-yocto-offgrid-rpi` (`nrf52840-hsm-kmod`)**:
   - Set a `.devnode` callback on `hsm_class` in [nrf52840_hsm.c](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c) (e.g., returning `0660` mode and `dialout` GID or `0660` default mode) so `devtmpfs` never leaves the node at `0600` even if `udev` is delayed or misses an event.
   - Scope [99-nrf52840-hsm.rules](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules) explicitly with `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm", KERNEL=="tty.hsm*", GROUP="dialout", MODE="0660", TAG+="systemd"` and verify `udevadm test` on the image.
   - Either register the USB endpoints as a proper Linux `tty_driver` (`tty_port`) in `nrf52840_hsm.c` OR support basic `TCGETS`/`TCSETS`/`TIOCMGET`/`TIOCEXCL`/`TCFLSH` stub ioctls + `.poll` (or update `hsm-cli` to open `/dev/tty.hsm*` directly as a raw `os.OpenFile(..., os.O_RDWR, 0)` stream without termios ioctls).
2. **`hsm-cli` (`internal/infra/serial/at_transport.go`)**:
   - For `/dev/tty.hsm*` character device nodes on Linux (or when `serial.Open` returns `ENOTTY` / `InvalidSerialPort`), fall back to opening the character device directly with `os.OpenFile(portPath, os.O_RDWR, 0)` wrapped in an `ATTransport`-compatible `Read`/`Write` adapter with deadline/timeout handling, avoiding TTY `ioctl` dependencies on raw `cdev` nodes.

- **Pros**: Eliminates both the `0600` `Permission denied` failure (defense-in-depth at kernel `devnode` + `udev` levels) and the subsequent `ENOTTY` failure when `gphsm` opens `/dev/tty.hsm*`.
- **Cons**: Requires rebuilding `nrf52840-hsm-kmod` (Yocto image/bundle) and `gphsm-arm64`.

### Option B: Udev Rule Fix Only (Without Kernel `.devnode` or `hsm-cli` Raw-Device Support)

- Only debug/fix why `99-nrf52840-hsm.rules` did not apply on the live device and trigger `udevadm control --reload-rules && udevadm trigger`.
- **Pros**: Minimal change if only testing udev.
- **Cons**: Does not protect against `0600` `devtmpfs` fallback and leaves `go.bug.st/serial`'s `TCGETS` `ENOTTY` failure unresolved.

---

## 4. Verification & Validation Plan

1. **Yocto Rootfs & Driver Verification**:
   - On the target Yocto device, verify `ls -ln /dev/tty.hsm*` reports `crw-rw---- 1 0 20` (`root:dialout`, `0660`) and `/dev/tty.hsm` symlink exists.
   - Verify `udevadm info /dev/tty.hsmF7820A1E3B160` includes `DEVLINKS=/dev/tty.hsm` and `TAGS=:systemd:`.
   - Verify `(exec 3<>/dev/tty.hsmF7820A1E3B160 && echo OPEN_OK)` succeeds as `hsmutil`.
2. **CLI End-to-End Verification**:
   - Run `gphsm device status` and `gphsm device reset` as `hsmutil` on the Yocto device and confirm AT command communication succeeds without `Permission denied` or `inappropriate ioctl for device`.
   - Run `go test ./...` in `hsm-cli` to confirm all unit tests pass.
