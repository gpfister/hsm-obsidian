---
title: "Implementation Plan: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility"
status: Implemented
date: 2026-12-19
tags:
  - plan
  - kernel
  - udev
  - cli
  - gphsm
  - serial
  - yocto
references:
  - "[[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037: Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback]]"
  - "[[Specification/Fix tty.hsm Permissions and Raw-Device TTY Compatibility|Technical Specification: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]"
  - "[[features/fix-tty-hsm-permissions-raw-serial|Feature: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]"
  - "[[investigations/2026-12-19 - tty.hsm Permission Denied and Raw Character-Device ENOTTY|Investigation: Permission denied Opening /dev/tty.hsm* on Yocto Appliance]]"
  - "[[00 - Index|Vault Index]]"
---

# Implementation Plan: Fix `/dev/tty.hsm*` Permissions & Raw-Device / TTY Compatibility

- **Date**: 2026-12-19
- **Feature Slug**: `fix-tty-hsm-permissions-raw-serial`
- **Target Branch**: `fix/tty-hsm-permissions-raw-serial`
- **Target Specification**: [[Specification/Fix tty.hsm Permissions and Raw-Device TTY Compatibility|Technical Specification]]
- **Repositories**: [`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi), [`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli)

---

## 1. Multi-Repository Overview & Isolation Strategy

All changes are isolated per repository in dedicated git worktrees (`.worktrees/fix-tty-hsm-permissions-raw-serial`) branched from `main` onto `fix/tty-hsm-permissions-raw-serial`.

| Order | Repository | Branch | Worktree Path | Local Deployment |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `hsm-yocto-offgrid-rpi` | `fix/tty-hsm-permissions-raw-serial` | `hsm-yocto-offgrid-rpi/.worktrees/fix-tty-hsm-permissions-raw-serial` | Not Required (OS image / kernel module build only) |
| 2 | `hsm-cli` | `fix/tty-hsm-permissions-raw-serial` | `hsm-cli/.worktrees/fix-tty-hsm-permissions-raw-serial` | Not Required (static CLI binary build & unit tests only) |

```mermaid
flowchart LR
    A["1. hsm-yocto-offgrid-rpi<br/>(.devnode 0660, udev rules, ioctl/poll)"] --> B["2. hsm-cli<br/>(raw cdev fallback + unit tests)"]
    B --> C["3. Cross-Repo Verification<br/>(go test, cli-build-all, Yocto recipe/image)"]
```

---

## 2. Repository 1: `hsm-yocto-offgrid-rpi`

1. **[`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c)**:
   - Add `hsm_devnode` callback (`*mode = 0660;`) guarded with `LINUX_VERSION_CODE >= KERNEL_VERSION(6, 2, 0)` and assign `hsm_class->devnode = hsm_devnode;` in `nrf52840_hsm_init()`.
   - Add `struct ktermios termios` to `struct hsm_port` (initialized in `hsm_probe()`, protected by `port->lock`).
   - Implement `.unlocked_ioctl` (`hsm_ioctl`) supporting `TCGETS`, `TCSETS`, `TCSETSW`, `TCSETSF`, `TIOCMGET`, `TIOCMSET`, `TIOCMBIS`, `TIOCMBIC`, `TIOCEXCL`, `TIOCNXCL`, `TCFLSH`, `TCSBRK`, and `FIONREAD`.
   - Implement `.poll` (`hsm_poll`) returning `EPOLLIN | EPOLLRDNORM | EPOLLOUT | EPOLLWRNORM` when connected or `EPOLLERR | EPOLLHUP` on disconnect.
   - Preserve `LIC_FILES_CHKSUM` lines 1–10 untouched.
2. **[`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules)**:
   - Explicitly scope rules with `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm"`.

---

## 3. Repository 2: `hsm-cli`

1. **[`at_transport.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/at_transport.go)** (plus [`raw_port_unix.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/raw_port_unix.go) / [`raw_port_windows.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/raw_port_windows.go) build-tag split):
   - Introduce internal `serialPort` interface (`Read`, `Write`, `Close`, `ResetInputBuffer`, `SetReadTimeout`).
   - Update `OpenAT(portPath string)` to try `serial.Open(portPath, mode)` first, return `EACCES` / `os.ErrPermission` immediately, and fall back to `openRawDevice(portPath)` on `ENOTTY` / `InvalidSerialPort`.
   - Implement `rawFilePort` using `SetReadDeadline` with `unix.Poll` fallback on `os.ErrNoDeadline` and bounded `ResetInputBuffer()` drain (`25ms`, `<= 50ms`).
2. **[`raw_port_unix_test.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/raw_port_unix_test.go)**:
   - Add unit tests for `rawFilePort` timeout (`0, nil`), `SendCommand` framing, `ResetInputBuffer`, `ENOTTY` fallback, and `EACCES` pass-through.

---

## 4. Verification Plan

- `go vet ./...` and `go test -count=1 ./...` in `hsm-cli` — **PASS**
- `CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build ./cmd/gphsm` — **PASS**
- Target hardware / Yocto verification: `make yocto-build-dev` / `make yocto-build-prod`, `ls -ln /dev/tty.hsm*` (`0660`, `dialout`), `udevadm info /dev/tty.hsm*`, and `gphsm device status` / `gphsm device reset` as `hsmutil` (pending on-target appliance rollout).
