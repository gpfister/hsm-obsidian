---
title: "ADR-0038: Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode"
status: Accepted
date: 2026-12-20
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
  - "[[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037: Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback]]"
  - "[[Specification/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output|Specification: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
  - "[[Plan/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output Implementation Plan|Implementation Plan: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
  - "[[features/fix-tty-hsm-naming-and-devices-output|Feature: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
  - "[[00 - Index|Vault Index]]"
---

# ADR-0038: Role-Based `/dev/tty.hsm*` Naming, `/dev/tty.hsm` Symlink Removal, Discovery Hardening, and Prod/Debug CLI `BuildMode`

## Context & Problem Statement

Following the permission and raw character-device fixes in [[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037]], three interrelated naming, discovery, and CLI output issues remained on the Yocto/Linux air-gapped HSM appliance (`hsm-yocto-offgrid-rpi` + `hsm-cli`):

1. **Inverted Numeric `/dev/tty.hsm*` Suffixes**:
   - In [`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c#L290-L370), `hsm_probe()` formatted device nodes using a sequential `port_index` (`"tty.hsm%s%d"`).
   - In production (`hsm_dev_mode == 0`), USB interfaces `0`/`1` (Zephyr debug console, `cdc_acm_uart0`) were suppressed, so interfaces `2`/`3` (HSM AT channel, `cdc_acm_uart1`) received `port_idx = 0` (`/dev/tty.hsm<serial>0`).
   - In development (`hsm_dev_mode != 0`), interfaces `0`/`1` received `port_idx = 0` (`/dev/tty.hsm<serial>0`) while interfaces `2`/`3` received `port_idx = 1` (`/dev/tty.hsm<serial>1`), inverting the meaning of suffix `0` between production and development builds.
2. **Duplicate Phantom Dongle in `gphsm devices`**:
   - [`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules) created a convenience symlink `/dev/tty.hsm` targeting `KERNEL=="tty.hsm*0"`.
   - `scanHSMDevNodes()` in [`discovery.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/discovery.go#L124-L166) globbed `/dev/tty.hsm*`, matching both `/dev/tty.hsm` and `/dev/tty.hsm<serial>0`. Because `ExtractBLEAddressFromPort("/dev/tty.hsm")` returned `""`, the symlink was grouped under `ble = "DEFAULT"` as a second phantom dongle.
3. **Unconditioned Verbose Output in `gphsm devices`**:
   - `runDeviceList()` in [`device.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/ui/cli/device.go#L81-L99) unconditionally printed multi-line metadata (`Connected HSM Keys`, `Serial / BLE`, `AT Data Port`, `Console Port`, `USB ID`, and blank line separators) in both production and development builds.

---

## Decision

Adopt four coordinated architectural changes across `hsm-yocto-offgrid-rpi` and `hsm-cli`:

### 1. Interface-Role Device Node Naming (`nrf52840_hsm.c`)
- Remove numeric `port_index` suffixing from device node naming in `hsm_probe()` and derive `dev_name` directly from `iface_num`:
  - `iface_num >= 2` (`cdc_acm_uart1`, HSM AT channel): `"tty.hsm%s"` $\rightarrow$ `/dev/tty.hsm<serial>` in **all** modes (prod and dev).
  - `iface_num < 2` (`cdc_acm_uart0`, Zephyr debug console, reachable only when `hsm_dev_mode != 0`): `"tty.hsm%s-debug"` $\rightarrow$ `/dev/tty.hsm<serial>-debug` in **development** mode only.
- Retain production filtering (`if (!hsm_dev_mode && (iface_num == 0 || iface_num == 1)) return -ENODEV;`).

### 2. Removal of `/dev/tty.hsm` udev Symlink (`99-nrf52840-hsm.rules`)
- Remove `SYMLINK+="tty.hsm"` completely so `/dev/tty.hsm` is never created.
- Preserve `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm", KERNEL=="tty.hsm*", GROUP="dialout", MODE="0660", TAG+="systemd"` so both `/dev/tty.hsm<serial>` and `/dev/tty.hsm<serial>-debug` receive `dialout` ownership and `0660` permissions.

### 3. CLI Serial Discovery Hardening (`hsm-cli/internal/infra/serial/discovery.go`)
- **`ExtractBLEAddressFromPort()`**: Strip trailing `-debug` (case-insensitive) before checking for 12-char or 16-char hexadecimal serials, ensuring `/dev/tty.hsm<serial>-debug` groups with `/dev/tty.hsm<serial>`.
- **`PortPriority()`**: Subtract `100` when `-debug` suffix is present (case-insensitive) so `/dev/tty.hsm<serial>` always outranks `/dev/tty.hsm<serial>-debug`, assigning `DataPort` to the AT channel and `ConsolePort` to the debug console.
- **`scanHSMDevNodes()`**: Explicitly skip bare `tty.hsm`, resolve symlinks via `filepath.EvalSymlinks()` (safely skipping dangling entries), and deduplicate canonical device paths before grouping into `DiscoveredDongle` structs.

### 4. Build-Time `BuildMode` & Conditioned `gphsm devices` Output (`hsm-cli` & `gphsm.bb`)
- Add `BuildMode = "prod"` (injectable via `-ldflags "-X github.com/gpfister/nrf52840-hsm-cli/internal/version.BuildMode=..."`) and `IsDebug() bool` (`strings.EqualFold(strings.TrimSpace(BuildMode), "debug")`) in [`version.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/version/version.go).
- Default `make build` / `make build-all` to `prod` and add `make build-debug` in [`hsm-cli/Makefile`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/Makefile).
- Wire `HSM_DEV_MODE` (`"0"` $\rightarrow$ `prod`, `"1"` $\rightarrow$ `debug`) into `go build -ldflags` in [`gphsm.bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-support/gphsm/gphsm.bb).
- In `runDeviceList(jsonOutput bool)`:
  - Preserve `--json` and empty-device output unchanged.
  - When `version.IsDebug()` is `true`: print full multi-line metadata with blank line separators.
  - When `version.IsDebug()` is `false` (prod): print a compact single line per device (`DataPort` and `Serial`) with no header lines and no blank lines between devices.

```mermaid
flowchart TD
    A["USB Attach (nRF52840 Dongle)"] --> B{"iface_num >= 2?"}
    B -->|Yes: AT Channel| C["/dev/tty.hsm&lt;serial&gt; (Prod &amp; Dev)"]
    B -->|No: Debug Console| D{"hsm_dev_mode != 0?"}
    D -->|No: Prod| E["-ENODEV (Suppressed)"]
    D -->|Yes: Dev| F["/dev/tty.hsm&lt;serial&gt;-debug"]
    C --> G["scanHSMDevNodes(): EvalSymlinks + Dedup + Skip tty.hsm"]
    F --> G
    G --> H["Group by Serial (PortPriority: AT &gt; -debug)"]
    H --> I{"version.IsDebug()?"}
    I -->|false: Prod| J["Compact 1-line/device (DataPort + Serial)"]
    I -->|true: Dev| K["Verbose Multi-line Metadata"]
```

---

## Consequences

- **Positive**:
  - Eliminates prod/dev device node inversion: `/dev/tty.hsm<serial>` always identifies the HSM AT channel in both production and development images.
  - Eliminates duplicate `DEFAULT` entries in `gphsm devices` at both the `udev` layer (no `/dev/tty.hsm` symlink) and the CLI discovery layer (canonical path deduplication).
  - Keeps production CLI output concise and script-friendly while preserving rich diagnostics in debug builds and unchanging `--json` output.
  - Maintains backward compatibility with macOS `/dev/tty.usbmodem*` / `/dev/cu.usbmodem*` and Linux `/dev/ttyACM*` discovery.
- **Trade-offs**:
  - Scripts or documentation referencing `/dev/tty.hsm` or `/dev/tty.hsm<serial>0` must be updated to `/dev/tty.hsm<serial>`.
  - Requires rebuilding `nrf52840-hsm-kmod` and `gphsm` in Yocto for target appliance deployment.
