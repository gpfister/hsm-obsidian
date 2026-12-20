---
title: "Technical Specification: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output"
status: Approved
date: 2026-12-20
tags:
  - specification
  - kernel
  - udev
  - cli
  - gphsm
  - serial
  - yocto
references:
  - "[[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038: Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode]]"
  - "[[Plan/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output Implementation Plan|Implementation Plan: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
  - "[[features/fix-tty-hsm-naming-and-devices-output|Feature: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
  - "[[00 - Index|Vault Index]]"
---

# Technical Specification: Linux `/dev/tty.hsm*` Naming, Duplicate `gphsm devices` Fix, and Prod/Debug `gphsm devices` Output

> [!NOTE]
> **Source Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/8a149e0f-f3df-47bd-bc64-3e15142a23ff/specification.md)  
> **Architecture Decision**: [[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038]]

---

## 1. Summary & Problem Motivation

Three interrelated issues affect device node naming, device discovery, and CLI output on the Yocto/Linux air-gapped HSM appliance (`hsm-yocto-offgrid-rpi` + `hsm-cli`):

1. **Inconsistent & Inverted `/dev/tty.hsm*` Device Node Naming**:
   - In `nrf52840_hsm.c`, `hsm_probe()` formats device nodes using a numeric `port_index` (`"tty.hsm%s%d"`).
   - In production (`hsm_dev_mode == 0`), USB interfaces `0`/`1` (`cdc_acm_uart0`) are suppressed, and interfaces `2`/`3` (`cdc_acm_uart1`) receive `port_idx = 0` (`/dev/tty.hsm<serial>0`).
   - In development (`hsm_dev_mode != 0`), interfaces `0`/`1` receive `port_idx = 0` (`/dev/tty.hsm<serial>0`) while interfaces `2`/`3` receive `port_idx = 1` (`/dev/tty.hsm<serial>1`), inverting the meaning of the `0` suffix.
   - **Goal**: Role-based naming: `/dev/tty.hsm<serial>` for the HSM AT channel (`iface_num >= 2`) in all modes, and `/dev/tty.hsm<serial>-debug` for the debug console (`iface_num < 2`) in development mode only.
2. **Duplicate Device Entry in `gphsm devices`**:
   - `99-nrf52840-hsm.rules` creates `/dev/tty.hsm` pointing to `KERNEL=="tty.hsm*0"`, causing `scanHSMDevNodes()` in `discovery.go` to match both `/dev/tty.hsm` and `/dev/tty.hsm<serial>0` and emit a phantom `ble = "DEFAULT"` entry.
   - **Goal**: Remove `SYMLINK+="tty.hsm"` completely, and harden `hsm-cli` discovery to skip bare `tty.hsm`, resolve/deduplicate symlinks, and properly group/prioritize `/dev/tty.hsm<serial>` vs `/dev/tty.hsm<serial>-debug`.
3. **Unconditioned Verbose Output in `gphsm devices`**:
   - `runDeviceList()` in `device.go` unconditionally prints multi-line metadata regardless of whether the binary is built for production or debugging.
   - **Goal**: Introduce build-time `BuildMode` (`"prod"` default, `"debug"` opt-in) in `hsm-cli` wired from `HSM_DEV_MODE` in `gphsm.bb`, outputting a compact single line per device in prod and full verbose metadata in debug.

---

## 2. Functional Requirements

### FR-1: Kernel Driver Interface-Role Naming (`hsm-yocto-offgrid-rpi`)
- **FR-1.1**: In [`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c#L290-L370), remove numeric `port_index` suffixing and derive `dev_name` from `iface_num`:
  - `iface_num >= 2` (HSM AT channel, `cdc_acm_uart1`): `"tty.hsm%s"` $\rightarrow$ `/dev/tty.hsm<serial>`.
  - `iface_num < 2` (Zephyr debug console, `cdc_acm_uart0`, when `hsm_dev_mode != 0`): `"tty.hsm%s-debug"` $\rightarrow$ `/dev/tty.hsm<serial>-debug`.
- **FR-1.2**: Retain existing production filtering (`if (!hsm_dev_mode && (iface_num == 0 || iface_num == 1)) return -ENODEV;`).
- **FR-1.3**: Update comments, module metadata, and documentation in `nrf52840_hsm.c`, [`nrf52840-hsm-kmod.bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/nrf52840-hsm-kmod.bb), `kas-prod.yml`, and `hsm-yocto-offgrid-rpi/README.md`.

### FR-2: Removal of `/dev/tty.hsm` udev Symlink (`hsm-yocto-offgrid-rpi`)
- **FR-2.1**: In [`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules), remove `SYMLINK+="tty.hsm"` completely.
- **FR-2.2**: Preserve `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm", KERNEL=="tty.hsm*", GROUP="dialout", MODE="0660", TAG+="systemd"`.

### FR-3: CLI Serial Discovery Hardening (`hsm-cli`)
- **FR-3.1**: In [`discovery.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/discovery.go#L36-L68), update `ExtractBLEAddressFromPort(portPath string)` to strip a trailing `-debug` suffix (case-insensitive) before checking for 12-char or 16-char hexadecimal serials.
- **FR-3.2**: In [`discovery.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/discovery.go#L81-L112), update `PortPriority(name string)` to strongly demote `-debug` paths (subtracting `100` case-insensitively) so `/dev/tty.hsm<serial>` always outranks `/dev/tty.hsm<serial>-debug`.
- **FR-3.3**: In `scanHSMDevNodes()` ([`discovery.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/discovery.go#L124-L166)):
  - Skip bare `/dev/tty.hsm` (`filepath.Base(m) == "tty.hsm"`).
  - Resolve symlinks via `filepath.EvalSymlinks()` (skipping dangling symlinks on error) and deduplicate canonical device paths before grouping.
- **FR-3.4**: Expand unit tests in [`discovery_test.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/discovery_test.go).

### FR-4: Prod vs Debug Build Mode & `gphsm devices` Output (`hsm-cli` & `hsm-yocto-offgrid-rpi`)
- **FR-4.1**: In [`version.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/version/version.go), add `BuildMode = "prod"` (injectable via `-ldflags "-X github.com/gpfister/nrf52840-hsm-cli/internal/version.BuildMode=debug"`) and `IsDebug() bool` (`strings.EqualFold(strings.TrimSpace(BuildMode), "debug")`).
- **FR-4.2**: In [`hsm-cli/Makefile`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/Makefile), default `make build` and `make build-all` to `prod`, and add `build-debug` injecting `BuildMode=debug`.
- **FR-4.3**: In [`gphsm.bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-support/gphsm/gphsm.bb), wire `HSM_DEV_MODE` (`"0"` = prod, `"1"` = debug) into `BuildMode` `-ldflags` when compiling from source.
- **FR-4.4**: In `runDeviceList()` ([`device.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/ui/cli/device.go#L81-L99)):
  - Preserve `jsonOutput == true` and `len(dongles) == 0` behavior unchanged.
  - `version.IsDebug() == true`: preserve full multi-line verbose output with blank line separators.
  - `version.IsDebug() == false` (prod): print only `d.DataPort` and `d.Serial` on a single line per device with no header/metadata lines and no blank lines between devices.
- **FR-4.5**: Add unit tests in `hsm-cli/internal/ui/cli/` verifying `runDeviceList` output in both `prod` and `debug` modes.

---

## 3. Non-Functional Requirements

- **Safety & Determinism**: Production kernel builds (`hsm_dev_mode=0`) never expose `cdc_acm_uart0` or create `/dev/tty.hsm`; AT channel node is always `/dev/tty.hsm<serial>` across prod and dev.
- **Backward Compatibility**: Preserves macOS `/dev/tty.usbmodem*` / `/dev/cu.usbmodem*`, Linux `/dev/ttyACM*`, and unchanged `gphsm devices --json` schema.
- **Performance & Bounds Safety**: `filepath.EvalSymlinks` runs only over `/dev/tty.hsm*` matches (<1ms); `snprintf` into `char dev_name[64]` remains bounds-safe.

---

## 4. Edge Cases & Mitigations

| Edge Case | Impact | Mitigation |
| :--- | :--- | :--- |
| USB device reports no serial (`udev->serial == NULL`) | `port->ble_address` falls back to `"DEFAULT"`, creating `/dev/tty.hsmDEFAULT` and `/dev/tty.hsmDEFAULT-debug`. | `ExtractBLEAddressFromPort` returns `""`, `scanHSMDevNodes` maps `""` to `"DEFAULT"`, and `PortPriority` demotes `-debug` by `-100`. |
| Very long USB serial string in `nrf52840_hsm.c` | Truncation of `-debug` suffix in `dev_name[64]`. | `ble_address` is typically 12–16 hex chars (`tty.hsm` + 16 + `-debug` = 29 bytes < 64); `snprintf` remains bounds-checked. |
| Case sensitivity in `-debug` suffix | Mixed/uppercase `-DEBUG` could bypass stripping or demotion. | Case-insensitive `strings.HasSuffix(strings.ToLower(...), "-debug")` in both functions. |
| Residual or manually created `/dev/tty.hsm` symlink | Re-introduces duplicate `DEFAULT` entry. | `scanHSMDevNodes` skips `tty.hsm` and deduplicates canonical paths via `filepath.EvalSymlinks`. |
| Dangling symlink in `/dev/tty.hsm*` | `filepath.EvalSymlinks` error. | Skip dangling symlink safely without crashing discovery. |
| `BuildMode` injected with whitespace/casing | `IsDebug()` mismatch. | Normalize with `strings.EqualFold(strings.TrimSpace(BuildMode), "debug")`. |

---

## 5. Verifiable Acceptance Criteria

1. **Kernel Driver (`nrf52840_hsm.c`)**: `hsm_probe()` creates `/dev/tty.hsm<serial>` for `iface_num >= 2` regardless of `hsm_dev_mode`; creates `/dev/tty.hsm<serial>-debug` for `iface_num < 2` only when `hsm_dev_mode != 0` (`-ENODEV` otherwise); no numeric `0`/`1` suffix.
2. **udev Rules (`99-nrf52840-hsm.rules`)**: `SYMLINK+="tty.hsm"` is absent; `GROUP="dialout", MODE="0660"` applies to both `/dev/tty.hsm<serial>` and `/dev/tty.hsm<serial>-debug`.
3. **CLI Discovery (`hsm-cli/internal/infra/serial`)**: `ExtractBLEAddressFromPort` returns `"F4CE368F12AB"` for both `/dev/tty.hsmF4CE368F12AB` and `/dev/tty.hsmF4CE368F12AB-debug`; `PortPriority` ranks AT > `-debug`; `scanHSMDevNodes` ignores bare `/dev/tty.hsm` and deduplicates symlinks.
4. **Build Mode & `gphsm devices` Output**: `version.IsDebug()` defaults to `false` (`prod`) and returns `true` for `debug`; `make build` / `make build-all` produce `prod`; `make build-debug` produces `debug`; `gphsm.bb` respects `HSM_DEV_MODE`; `runDeviceList(false)` formats compact lines in `prod` and verbose metadata in `debug`.
5. **Automated Tests**: `go test -v ./...` in `hsm-cli` passes 100%.
