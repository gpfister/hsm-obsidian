---
title: "Technical Specification: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility"
status: Approved
date: 2026-12-19
tags:
  - specification
  - kernel
  - udev
  - cli
  - gphsm
  - serial
  - yocto
references:
  - "[[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037: Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback]]"
  - "[[Plan/Fix tty.hsm Permissions and Raw-Device TTY Compatibility Implementation Plan|Implementation Plan: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]"
  - "[[investigations/2026-12-19 - tty.hsm Permission Denied and Raw Character-Device ENOTTY|Investigation: Permission denied Opening /dev/tty.hsm* on Yocto Appliance]]"
  - "[[00 - Index|Vault Index]]"
---

# Specification: Fix `/dev/tty.hsm*` Permissions & Raw-Device / TTY Compatibility

> [!NOTE]
> **Source Assessment**: [[investigations/2026-12-19 - tty.hsm Permission Denied and Raw Character-Device ENOTTY|Issue Assessment]] ([issue-assessment.md](file:///Users/gpfister/.gemini/antigravity/brain/e8d5c6a5-394e-477d-8d26-6b297ab63e39/issue-assessment.md))  
> **Selected Solution**: Option A — Fix kernel driver `.devnode` permissions and `udev` rule scoping in `hsm-yocto-offgrid-rpi` (`nrf52840-hsm-kmod`), and add raw character-device / TTY compatibility across `nrf52840_hsm.c` and `hsm-cli`.

---

## 1. Summary & Problem Motivation

When running `gphsm` commands (`gphsm device reset`, `gphsm device status`) as the unprivileged appliance operator `hsmutil` on the Yocto-powered Raspberry Pi appliance, opening `/dev/tty.hsm<ble_address><port>` failed with:

```text
Error: failed to open serial port /dev/tty.hsmF7820A1E3B160: Permission denied
```

Two coupled root causes were identified:
1. **Primary (`0600` `devtmpfs` node & unapplied `udev` rule)**: [`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c#L303) did not assign a `.devnode` callback to `hsm_class`, leaving `devtmpfs` nodes at `0600`, and [`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules#L1-L5) lacked `ACTION` and `SUBSYSTEM` scoping.
2. **Secondary (`ENOTTY` on raw `cdev` nodes)**: [`OpenAT()`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/at_transport.go#L42-L59) uses `go.bug.st/serial`, which issues TTY termios/modem `ioctl`s and `select()` that fail with `ENOTTY` against a raw `cdev` lacking `.unlocked_ioctl` and `.poll`.

---

## 2. Functional Requirements

### FR-1: Kernel Driver `.devnode` Default Permissions (`hsm-yocto-offgrid-rpi`)
- Define `hsm_devnode` in [`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c) setting `*mode = 0660;` (compatible with Linux 6.12+ `const struct device *` signature) and assign `hsm_class->devnode = hsm_devnode;` after `class_create(DRIVER_NAME)`.

### FR-2: Explicit `udev` Rule Scoping (`hsm-yocto-offgrid-rpi`)
- Update [`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules):
  - `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm", KERNEL=="tty.hsm*", GROUP="dialout", MODE="0660", TAG+="systemd"`
  - `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm", KERNEL=="tty.hsm*0", SYMLINK+="tty.hsm"`

### FR-3: Kernel Driver TTY `ioctl` / `poll` Compatibility (`hsm-yocto-offgrid-rpi`)
- Extend `hsm_fops` in [`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c) with `.unlocked_ioctl` (handling `TCGETS`, `TCSETS`, `TCSETSW`, `TCSETSF`, `TIOCMGET`, `TIOCMSET`, `TIOCMBIS`, `TIOCMBIC`, `TIOCEXCL`, `TIOCNXCL`, `TCFLSH`, `TCSBRK`, `FIONREAD`) and `.poll` (returning `EPOLLIN | EPOLLRDNORM | EPOLLOUT | EPOLLWRNORM` when connected or `EPOLLERR | EPOLLHUP` on disconnect).

### FR-4: Raw Character-Device Fallback in `hsm-cli` (`hsm-cli`)
- Introduce an internal `serialPort` interface in [`at_transport.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/at_transport.go) and fall back to `os.OpenFile(portPath, os.O_RDWR, 0)` wrapped in `rawFilePort` when `serial.Open()` fails with `ENOTTY` / `InvalidSerialPort`.
- Keep `go.bug.st/serial` as primary for standard TTYs and mock PTYs, and never mask `EACCES` / `os.ErrPermission`.

---

## 3. Non-Functional Requirements

- **Latency**: Bounded `ResetInputBuffer()` drain (`<= 50ms` when idle) and non-blocking `Read()` timeout matching `go.bug.st/serial` (`0, nil` on timeout).
- **Concurrency**: `t.mu` (`sync.Mutex`) in `SerialATTransport`; `port->lock` (`struct mutex`) in `nrf52840_hsm.c` without deadlocks.
- **Security**: Strictly `0660` (`root:dialout`), never `0666`; no `setuid` or capability escalation; `copy_from_user` / `copy_to_user` pointer validation returning `-EFAULT` on invalid memory.

---

## 4. Verifiable Acceptance Criteria

1. **Kernel Driver & `udev` (`hsm-yocto-offgrid-rpi`)**:
   - `nrf52840_hsm.c` compiles cleanly against Yocto Linux 6.12+.
   - On target hardware: `ls -ln /dev/tty.hsm*` shows `crw-rw----` (`0660`) with `dialout` (GID `20`), `/dev/tty.hsm` symlink exists, `udevadm info` shows `DEVLINKS=/dev/tty.hsm` and `TAGS=:systemd:`, and `(exec 3<>/dev/tty.hsm* && echo OPEN_OK)` succeeds as `hsmutil`.
2. **Host CLI (`hsm-cli`)**:
   - `go test ./...` passes 100%, including new tests for `rawFilePort` timeout, `ResetInputBuffer`, `SendCommand` framing, `ENOTTY` fallback, and `EACCES` pass-through.
   - `make cli-build-all` succeeds with `CGO_ENABLED=0` for Linux/Windows targets.
   - On target hardware: `gphsm device status` and `gphsm device reset` succeed as `hsmutil`.
