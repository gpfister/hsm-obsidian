---
title: "Feature: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility"
status: Approved
date: 2026-12-19
tags:
  - feature
  - kernel
  - udev
  - cli
  - gphsm
  - serial
  - yocto
references:
  - "[[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037: Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback]]"
  - "[[Specification/Fix tty.hsm Permissions and Raw-Device TTY Compatibility|Technical Specification: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]"
  - "[[Plan/Fix tty.hsm Permissions and Raw-Device TTY Compatibility Implementation Plan|Implementation Plan: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]"
  - "[[investigations/2026-12-19 - tty.hsm Permission Denied and Raw Character-Device ENOTTY|Investigation: Permission denied Opening /dev/tty.hsm* on Yocto Appliance]]"
  - "[[Architecture/07 - Air-Gapped RPi HSM OS Architecture|Air-Gapped RPi HSM OS Architecture]]"
  - "[[00 - Index|Vault Index]]"
---

# Feature: Fix `/dev/tty.hsm*` Permissions & Raw-Device / TTY Compatibility

## 1. Feature Summary

This feature resolves `Permission denied` and latent `ENOTTY` failures when the unprivileged `hsmutil` operator runs `gphsm` commands (`gphsm device status`, `gphsm device reset`) against `/dev/tty.hsm<ble_address><port>` on the **air-gapped Raspberry Pi HSM appliance** ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and **host CLI** ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli)).

It implements a **defense-in-depth** architecture across kernel `devtmpfs`, `udev`, and the Go serial transport layer (see [[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037]]):

1. **Kernel Driver `.devnode` Permissions (`nrf52840-hsm-kmod`)**: Assigns `hsm_class->devnode = hsm_devnode;` (`*mode = 0660;` with Linux 6.2+ `const struct device *` guard) so `devtmpfs` creates `/dev/tty.hsm*` with `0660` (`crw-rw----`, never `0666`) even if `udev` is delayed.
2. **Explicit `udev` Rule Scoping (`99-nrf52840-hsm.rules`)**: Scopes both rules with `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm"` to enforce `GROUP="dialout"`, `MODE="0660"`, `TAG+="systemd"`, and `SYMLINK+="tty.hsm"`.
3. **Kernel Driver TTY `ioctl` & `.poll` Compatibility (`nrf52840_hsm.c`)**: Extends `struct hsm_port` with a `port->lock`-protected `struct ktermios termios`, implements `.unlocked_ioctl` (`TCGETS`, `TCSETS*`, `TIOCMGET/SET/BIS/BIC`, `TIOCEXCL/NXCL`, `TCFLSH`, `TCSBRK`, `FIONREAD` with `copy_from_user`/`copy_to_user` `-EFAULT` checks), and implements `.poll` (`EPOLLIN | EPOLLRDNORM | EPOLLOUT | EPOLLWRNORM` when connected; `EPOLLERR | EPOLLHUP` on disconnect).
4. **Raw Character-Device Fallback (`hsm-cli`)**: Abstracts `SerialATTransport.port` behind an internal `serialPort` interface, keeps `go.bug.st/serial` as primary for standard TTYs and mock PTYs, surfaces `EACCES`/`os.ErrPermission` immediately, and falls back to `rawFilePort` (`os.OpenFile(..., os.O_RDWR, 0)` with `SetReadDeadline` + `unix.Poll` fallback and `25ms` bounded `ResetInputBuffer()`) on `ENOTTY` / `InvalidSerialPort`.

```mermaid
flowchart TD
    A["gphsm OpenAT(portPath)"] --> B["serial.Open(portPath, mode)"]
    B -->|Success| C["Standard TTY / PTY / Kernel ioctl+poll"]
    B -->|EACCES / EPERM| D["Return Permission Error Immediately"]
    B -->|ENOTTY / InvalidSerialPort| E["openRawDevice(portPath) via os.OpenFile(O_RDWR)"]
    E --> F["rawFilePort (SetReadDeadline + unix.Poll fallback)"]
```

---

## 2. Implemented Changes

| Repository | Branch / Commit | File | Summary |
| :--- | :--- | :--- | :--- |
| `hsm-yocto-offgrid-rpi` | `fix/tty-hsm-permissions-raw-serial` (`78d57851`) | [`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c) | Added `hsm_devnode()` (`0660`), `hsm_ioctl()`, `hsm_poll()`, and initialized `termios`, `modem_status`, and `excl` in `hsm_probe()`. |
| `hsm-yocto-offgrid-rpi` | `fix/tty-hsm-permissions-raw-serial` (`78d57851`) | [`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules) | Added `ACTION=="add\|change", SUBSYSTEM=="nrf52840_hsm"` scoping to both rules. |
| `hsm-cli` | `fix/tty-hsm-permissions-raw-serial` (`f442e8b0`) | [`at_transport.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/at_transport.go) | Introduced `serialPort` interface, `isPermissionError()`, `shouldFallbackToRawPort()`, and raw-port fallback in `OpenAT()`. |
| `hsm-cli` | `fix/tty-hsm-permissions-raw-serial` (`f442e8b0`) | [`raw_port_unix.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/raw_port_unix.go) | Implemented `rawFilePort` (`SetReadDeadline` + `unix.Poll` fallback, `25ms` bounded `ResetInputBuffer`, `unix.ENOTTY` detection). |
| `hsm-cli` | `fix/tty-hsm-permissions-raw-serial` (`f442e8b0`) | [`raw_port_windows.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/raw_port_windows.go) | Build-tagged Windows stub for cross-compilation (`CGO_ENABLED=0`). |
| `hsm-cli` | `fix/tty-hsm-permissions-raw-serial` (`f442e8b0`) | [`raw_port_unix_test.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/raw_port_unix_test.go) | Unit tests covering deadline/poll read timeouts, `SendCommand` round-trip, bounded `ResetInputBuffer`, and `ENOTTY` fallback without masking `EACCES`. |

---

## 3. Verification & Acceptance Status

- **Host CLI (`hsm-cli`)**:
  - `go vet ./...`: **PASS**
  - `go test -count=1 ./...`: **PASS** across all packages (`internal/domain`, `internal/infra/protocol`, `internal/infra/serial`, `internal/ui/cli`, `internal/usecases`, `internal/version`).
  - `CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build ./cmd/gphsm`: **PASS**
- **Yocto & Target Hardware (`hsm-yocto-offgrid-rpi`)**:
  - Static code review verified all FR-1..FR-4 and NFR requirements.
  - Yocto BitBake kernel module build (`nrf52840-hsm-kmod`) and on-target Raspberry Pi hardware verification (`ls -ln /dev/tty.hsm*`, `udevadm info`, `gphsm device status` as `hsmutil`) are pending target appliance build/deployment.
