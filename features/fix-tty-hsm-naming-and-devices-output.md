---
title: "Feature: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output"
status: Implemented (Verified, Pending Merge)
date: 2026-12-20
updated: 2026-12-22
tags:
  - feature
  - kernel
  - udev
  - cli
  - gphsm
  - serial
  - yocto
references:
  - "[[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038: Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode]]"
  - "[[Specification/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output|Specification: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
  - "[[Plan/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output Implementation Plan|Implementation Plan: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
  - "[[features/fix-tty-hsm-permissions-raw-serial|Feature: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]"
  - "[[Architecture/07 - Air-Gapped RPi HSM OS Architecture|Air-Gapped RPi HSM OS Architecture]]"
  - "[[00 - Index|Vault Index]]"
---

# Feature: Linux `/dev/tty.hsm*` Naming, Duplicate `gphsm devices` Fix, and Prod/Debug `gphsm devices` Output

## 1. Feature Summary

This feature standardizes Linux HSM device node naming, eliminates duplicate device entries in `gphsm devices`, and conditions `gphsm devices` CLI output on a build-time `BuildMode` across [`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) and [`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (see [[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038]]):

1. **Interface-Role Device Node Naming (`nrf52840_hsm.c`)**: Replaces inverted numeric `0`/`1` `port_index` suffixes with `/dev/tty.hsm<serial>` for the HSM AT channel (`iface_num >= 2`, all modes) and `/dev/tty.hsm<serial>-debug` for the Zephyr debug console (`iface_num < 2`, `hsm_dev_mode != 0` only).
2. **Removal of `/dev/tty.hsm` udev Symlink (`99-nrf52840-hsm.rules`)**: Removes `SYMLINK+="tty.hsm"` while preserving `GROUP="dialout", MODE="0660", TAG+="systemd"` for `KERNEL=="tty.hsm*"`.
3. **CLI Serial Discovery Hardening (`discovery.go`)**: Strips `-debug` case-insensitively in `ExtractBLEAddressFromPort()`, demotes `-debug` by `-100` in `PortPriority()`, skips bare `tty.hsm`, and deduplicates canonical paths via `filepath.EvalSymlinks()` in `scanHSMDevNodesFromGlob()`.
4. **Prod/Debug `BuildMode` & `gphsm devices` Output (`version.go`, `device.go`, `Makefile`, `gphsm.bb`)**: Introduces `BuildMode = "prod"` (wired from `HSM_DEV_MODE` in `gphsm.bb` and `make build-debug` in `hsm-cli`), emitting compact single-line output (`DataPort` + `Serial`) in production and verbose multi-line metadata in debug builds while keeping `gphsm devices --json` invariant.

---

## 2. Implementation & Verification Status

- **Status**: **Implemented & Verified (Pending Merge)** (`slug=fix-tty-hsm-naming`).
- **Code Review**: **PASSED** ([review-fix-tty-hsm-naming.md](file:///Users/gpfister/.gemini/antigravity/brain/7e416491-ece1-4ecc-a95c-c019f7c1cb0d/review-fix-tty-hsm-naming.md)) — all planned changes verified with zero unplanned changes.
- **Verified Commits & Worktrees**:
  - `hsm-yocto-offgrid-rpi` commit `b204cb3` on `bugfix/tty-hsm-naming-and-devices-output` (`hsm-yocto-offgrid-rpi/.worktrees/fix-tty-hsm-naming`):
    - Modified `nrf52840_hsm.c`, `99-nrf52840-hsm.rules`, `gphsm.bb`, `nrf52840-hsm-kmod.bb`, `kas-prod.yml`, `README.md`.
  - `hsm-cli` commit `f5ab24b` on `bugfix/tty-hsm-naming-and-devices-output` (`hsm-cli/.worktrees/fix-tty-hsm-naming`):
    - Modified/added `internal/infra/serial/discovery.go`, `internal/infra/serial/discovery_test.go`, `internal/version/version.go`, `Makefile`, `internal/ui/cli/device.go`, `internal/ui/cli/device_test.go`, `internal/ui/cli/version_test.go`.
- **Verification Results**:
  - `hsm-cli`: `go test -count=1 ./...` **PASS** (all 6 packages: `domain`, `protocol`, `serial`, `cli`, `usecases`, `version`).
  - `hsm-cli`: `go vet ./...`, `make build`, and `make build-debug` **PASS**.
  - `hsm-yocto-offgrid-rpi`: `grep -rn "tty\.hsm" meta-hsm-os/ kas-prod.yml README.md` **PASS** (zero remaining `tty.hsm*0`, `tty.hsm%s%d`, or `SYMLINK+="tty.hsm"` references).
