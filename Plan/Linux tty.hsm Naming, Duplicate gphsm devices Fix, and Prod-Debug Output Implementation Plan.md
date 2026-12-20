---
title: "Implementation Plan: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output"
status: Approved
date: 2026-12-20
tags:
  - plan
  - kernel
  - udev
  - cli
  - gphsm
  - serial
  - yocto
references:
  - "[[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038: Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode]]"
  - "[[Specification/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output|Specification: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
  - "[[features/fix-tty-hsm-naming-and-devices-output|Feature: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
  - "[[00 - Index|Vault Index]]"
---

# Implementation Plan: Linux `/dev/tty.hsm*` Naming, Duplicate `gphsm devices` Fix, and Prod/Debug `gphsm devices` Output

> [!NOTE]
> **Source Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/5dfdd970-b980-487c-a36e-05ad1394f116/plan.md)  
> **Source Specification**: [[Specification/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output|Technical Specification]]  
> **Target Repositories**: `hsm-yocto-offgrid-rpi`, `hsm-cli`  
> **Design Resources**: N/A — Non-UI task

---

## 1. Repository Isolation, Branching & Worktree Strategy

| Repository | Base Branch | Feature/Bugfix Branch | Worktree Path | Slug |
| :--- | :--- | :--- | :--- | :--- |
| `hsm-yocto-offgrid-rpi` | `main` | `bugfix/tty-hsm-naming-and-devices-output` | `hsm-yocto-offgrid-rpi/.worktrees/fix-tty-hsm-naming` | `fix-tty-hsm-naming` |
| `hsm-cli` | `main` | `bugfix/tty-hsm-naming-and-devices-output` | `hsm-cli/.worktrees/fix-tty-hsm-naming` | `fix-tty-hsm-naming` |

---

## 2. Local Deployment Assessment

- **`hsm-yocto-offgrid-rpi`**: **Local Deployment Not Required** — `Makefile` targets invoke containerized Kas (`scripts/run-kas.sh`) for cross-compiling embedded Raspberry Pi OS images (`.wic` / `.raucb`) and `scripts/verify-security-configs.sh` for static verification.
- **`hsm-cli`**: **Local Deployment Not Required** — `Makefile` targets compile the `gphsm` CLI binary and run Go unit tests.

---

## 3. Repository 1: `hsm-yocto-offgrid-rpi`

**Worktree**: `hsm-yocto-offgrid-rpi/.worktrees/fix-tty-hsm-naming`  
**Branch**: `bugfix/tty-hsm-naming-and-devices-output`

- **Step 1.1: Kernel Driver Interface-Role Naming (`FR-1.1`, `FR-1.2`, `FR-1.3`)** — Modify [`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c):
  - Retain production filtering (`if (!hsm_dev_mode && (iface_num == 0 || iface_num == 1)) return -ENODEV;`).
  - Remove numeric `port_idx` / `port->port_index` calculation and usage for node naming.
  - Derive `dev_name` from `iface_num`: `"tty.hsm%s"` when `iface_num >= 2`, `"tty.hsm%s-debug"` when `iface_num < 2`.
- **Step 1.2: Remove `/dev/tty.hsm` udev Symlink Rule (`FR-2.1`, `FR-2.2`)** — Modify [`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules):
  - Remove `SYMLINK+="tty.hsm"` rule and comment; preserve `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm", KERNEL=="tty.hsm*", GROUP="dialout", MODE="0660", TAG+="systemd"`.
- **Step 1.3: Wire `HSM_DEV_MODE` to `BuildMode` in `gphsm.bb` (`FR-4.3`)** — Modify [`gphsm.bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-support/gphsm/gphsm.bb):
  - Compute `BUILD_MODE="prod"` (`HSM_DEV_MODE == "0"`) or `BUILD_MODE="debug"` (`HSM_DEV_MODE == "1"`) in `do_compile()` and inject `-X github.com/gpfister/nrf52840-hsm-cli/internal/version.BuildMode=${BUILD_MODE}`.
- **Step 1.4: Update Recipe Metadata & Documentation (`FR-1.3`)** — Update [`nrf52840-hsm-kmod.bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/nrf52840-hsm-kmod.bb), [`kas-prod.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/kas-prod.yml), and [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/README.md).
- **Step 1.5: Verification** — Run `./scripts/verify-security-configs.sh` and `grep -rn "tty\.hsm" meta-hsm-os/ kas-prod.yml README.md`.

---

## 4. Repository 2: `hsm-cli`

**Worktree**: `hsm-cli/.worktrees/fix-tty-hsm-naming`  
**Branch**: `bugfix/tty-hsm-naming-and-devices-output`

- **Step 2.1: Harden Serial Discovery (`FR-3.1`, `FR-3.2`, `FR-3.3`)** — Modify [`discovery.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/discovery.go):
  - `ExtractBLEAddressFromPort`: case-insensitively strip trailing `-debug` before 12/16-char hex serial checks.
  - `PortPriority`: case-insensitively detect `-debug` and subtract `100`.
  - `scanHSMDevNodes`: skip bare `tty.hsm`, resolve symlinks via `filepath.EvalSymlinks` (skipping dangling entries), and deduplicate canonical paths.
- **Step 2.2: Add `BuildMode` & `IsDebug()` (`FR-4.1`)** — Modify [`version.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/version/version.go):
  - Add `BuildMode = "prod"` and `IsDebug() bool`.
- **Step 2.3: Update `Makefile` Build Targets (`FR-4.2`)** — Modify [`hsm-cli/Makefile`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/Makefile):
  - Default `BUILD_MODE ?= prod` in `VERSION_LDFLAGS` and add `build-debug` target.
- **Step 2.4: Condition `gphsm devices` Output (`FR-4.4`)** — Modify [`device.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/ui/cli/device.go):
  - Preserve `--json` and empty-device output; emit compact single-line output (`DataPort` + `Serial`) in `prod` and verbose multi-line metadata in `debug`.
- **Step 2.5: Unit Tests (`FR-3.4`, `FR-4.5`)** — Update [`discovery_test.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/internal/infra/serial/discovery_test.go), create/update `internal/ui/cli/device_test.go`, and update `internal/ui/cli/version_test.go`.
- **Step 2.6: Verification** — Run `go test -v ./...`, `make build`, `make build-debug`, and `make build-all`.

---

## 5. Cross-Repository Dependency & Execution Order

1. `hsm-yocto-offgrid-rpi` and `hsm-cli` changes can proceed in parallel in their respective `.worktrees/fix-tty-hsm-naming` worktrees.
2. `gphsm.bb` passes `-X github.com/gpfister/nrf52840-hsm-cli/internal/version.BuildMode=...`, matching `version.BuildMode` in `hsm-cli` Step 2.2.
