---
title: Workspace Git Status & Repository Topologies
tags:
  - git
  - status
  - repository
  - branches
created: 2026-10-31
updated: 2026-12-27
lifecycle_phase: Phase 6 Post-Merge Complete — Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output
feature: "[[features/fix-tty-hsm-naming-and-devices-output|Feature: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
plan: "[[Plan/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output Implementation Plan|Implementation Plan: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
adrs:
  - "[[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038: Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode]]"
specification: "[[Specification/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output|Technical Specification: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]"
changelog: "[[Changelog|Workspace Release Changelog]]"
---

# Workspace Git Status & Repository Topologies

This document tracks real-time Git branch topologies, commit records, working directory statuses, and merged feature branches across the multi-repository workspace.

---

## 1. Repository Status Overview

| Repository | Path | Active Branch | Tracking / Upstream | Latest Commit | Working Tree Status | Release / Lifecycle Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Workspace Root** | [nrf52840-hsm](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) | `main` | Up to date with `origin/main` | `966b004` (*docs(workspace): document targeted authentication persistence and filesystem labeling*) | **Clean** | **Production Ready** |
| **Firmware** | [hsm-ncs-firmware](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) | `main` | Up to date with `origin/main` | `7f516bd` (*docs(firmware): document dual-mode authentication in README*) | **Clean** | **Production Ready** |
| **CLI** | [hsm-cli](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) | `main` | Up to date with `origin/main` | `09cb422` (*fix(serial,cli): harden tty.hsm* discovery and condition devices output on BuildMode (#6)*) | **Modified** (`README.md`) | **Phase 6 Post-Merge Complete** |
| **PKCS#11 Provider** | [hsm-pkcs11](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-pkcs11) | `main` | Up to date with `origin/main` | `d25adea` (*docs(p11): align protocol ID reference with ADR-0013 in README*) | **Clean** | **Production Ready** |
| **Air-Gapped OS** | [hsm-yocto-offgrid-rpi](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) | `main` | Up to date with `origin/main` | `0133833` (*fix(hsm-kmod,gphsm): use role-based /dev/tty.hsm* naming, drop tty.hsm symlink, wire HSM_DEV_MODE to BuildMode (#3)*) | **Modified** (`README.md`) | **Phase 6 Post-Merge Complete** |
| **Obsidian Vault** | [hsm-obsidian](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) | `main` (worktree `docs/fix-tty-hsm-naming`) | Up to date with `origin/main` (worktree ahead) | `947b8b7` (*docs: /dev/tty.hsm* permissions & raw character-device fallback (#3)*) | **Clean** (worktree `docs/fix-tty-hsm-naming` active) | **Phase 6 Post-Merge Complete** |

---

## 1.0 Merged Milestone: Linux `/dev/tty.hsm*` Naming, Duplicate `gphsm devices` Fix, and Prod/Debug Output (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Standardization of Linux HSM device node naming, elimination of duplicate device entries in `gphsm devices`, and `BuildMode`-conditioned `gphsm devices` output across the air-gapped Raspberry Pi HSM appliance ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and host CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli)) successfully merged into `main`. Replaces inverted numeric `0`/`1` `port_index` suffixes in `nrf52840-hsm-kmod` with `/dev/tty.hsm<serial>` (AT channel) and `/dev/tty.hsm<serial>-debug` (Zephyr console, `hsm_dev_mode != 0` only), removes the redundant `/dev/tty.hsm` udev symlink, hardens `gphsm` serial discovery (`-debug` stripping/demotion, bare `tty.hsm` skip, `filepath.EvalSymlinks` deduplication), and introduces `BuildMode` (`prod` vs `debug`) wired from `HSM_DEV_MODE` in `gphsm.bb` and `make build-debug` in `hsm-cli`.
>
> - **Lifecycle Phase**: Phase 6 Post-Merge Complete (Merged into `main`).
> - **Base Branch**: `main`
> - **Merged Pull Requests & Commits**:
>   - **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged PR [#3 (https://github.com/gpfister/hsm-yocto-rpi/pull/3)](https://github.com/gpfister/hsm-yocto-rpi/pull/3) from `bugfix/tty-hsm-naming-and-devices-output` into `main` (Worktree/branch cleaned up)
>     - Commit: [`0133833`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`01338337bcbd83145b6a3c0a74bf83d435309063`) — *fix(hsm-kmod,gphsm): use role-based /dev/tty.hsm* naming, drop tty.hsm symlink, wire HSM_DEV_MODE to BuildMode (#3)*
>   - **Host Management CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: Merged PR [#6 (https://github.com/gpfister/hsm-cli/pull/6)](https://github.com/gpfister/hsm-cli/pull/6) from `bugfix/tty-hsm-naming-and-devices-output` into `main` (Worktree/branch cleaned up)
>     - Commit: [`09cb422`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`09cb4227f52a916bc0d02727b080626b704de735`) — *fix(serial,cli): harden tty.hsm* discovery and condition devices output on BuildMode (#6)*
>   - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `docs/fix-tty-hsm-naming`
>     - Commit: [`f3b8909`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) — *docs: post-plan ADR-0038, spec, plan, and feature for tty.hsm naming & devices output*
>     - Commit: [`d515327`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) — *docs(pre-merge): update RPi OS architecture and feature status for tty.hsm naming & BuildMode*
> - **Branch Cleanup**: Feature branches and worktrees (`bugfix/tty-hsm-naming-and-devices-output` / `fix-tty-hsm-naming`) cleanly merged and removed across `hsm-yocto-offgrid-rpi` and `hsm-cli`.
> - **Architecture Decision Records**:
>   - [[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038: Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode]]
> - **Technical Specification & Plan**:
>   - [[Specification/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output|Technical Specification: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]
>   - [[Plan/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output Implementation Plan|Implementation Plan: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]
>   - [[features/fix-tty-hsm-naming-and-devices-output|Feature Specification: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]
> - **Release Changelog**: [[Changelog|Workspace Release Changelog]]

### 1.0.0 Multi-Repository Git Topology

```mermaid
gitGraph
    commit id: "main (base)"
    branch "bugfix/tty-hsm-naming (yocto)" order: 1
    checkout "bugfix/tty-hsm-naming (yocto)"
    commit id: "0133833 (role naming + BuildMode)"
    checkout main
    branch "bugfix/tty-hsm-naming (cli)" order: 2
    checkout "bugfix/tty-hsm-naming (cli)"
    commit id: "09cb422 (discovery + BuildMode)"
    checkout main
    merge "bugfix/tty-hsm-naming (yocto)" id: "Yocto PR #3"
    merge "bugfix/tty-hsm-naming (cli)" id: "CLI PR #6"
    branch "docs/fix-tty-hsm-naming" order: 3
    checkout "docs/fix-tty-hsm-naming"
    commit id: "f3b8909 (ADR-0038, spec, plan)"
    commit id: "d515327 (pre-merge arch & feature)"
    commit id: "post-merge (git-status & changelog)"
    checkout main
```

### Deliverable Components & Post-Merge Verifications
1. **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**:
   - Merged PR [#3](https://github.com/gpfister/hsm-yocto-rpi/pull/3) into `main` at [`0133833`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi).
   - Replaced numeric `0`/`1` `port_index` suffixes in [`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c) with `/dev/tty.hsm<serial>` (AT channel) and `/dev/tty.hsm<serial>-debug` (Zephyr console, `hsm_dev_mode != 0` only).
   - Removed `SYMLINK+="tty.hsm"` from [`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules).
   - Wired `HSM_DEV_MODE` to `BuildMode` (`prod` vs `debug`) in `gphsm.bb`.
2. **Host Management CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**:
   - Merged PR [#6](https://github.com/gpfister/hsm-cli/pull/6) into `main` at [`09cb422`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli).
   - Hardened `discovery.go` (`-debug` stripping/demotion, bare `tty.hsm` skip, `filepath.EvalSymlinks` deduplication) and conditioned `gphsm devices` human output on `BuildMode` while keeping `--json` invariant.
   - Verified with `go test -count=1 ./...`, `go vet ./...`, `make build`, and `make build-debug`.

---

## 1.0a Merged Milestone: Fix `/dev/tty.hsm*` Permissions & Raw-Device / TTY Compatibility (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Defense-in-depth resolution of `/dev/tty.hsm*` `Permission denied` (`EACCES`) and latent `ENOTTY` failures for the unprivileged `hsmutil` operator on the air-gapped Raspberry Pi HSM appliance ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and host CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli)) successfully merged into `main`. Enforces `0660` (`crw-rw----`) devtmpfs permissions in `nrf52840-hsm-kmod`, scopes `99-nrf52840-hsm.rules` to `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm"`, implements TTY `termios` `ioctl` and `.poll` support in `nrf52840_hsm.c`, and adds a bounded raw character-device fallback (`rawFilePort`) in `gphsm` on `ENOTTY` without masking `EACCES`.
>
> - **Lifecycle Phase**: Phase 6 Post-Merge Complete (Merged into `main`).
> - **Base Branch**: `main`
> - **Merged Pull Requests & Commits**:
>   - **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged PR [#2 (https://github.com/gpfister/hsm-yocto-rpi/pull/2)](https://github.com/gpfister/hsm-yocto-rpi/pull/2) from `fix/tty-hsm-permissions-raw-serial` into `main` (Worktree/branch cleaned up)
>     - Commit: [`ba96a96`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`ba96a96df96eb04fede59ff7095e222a7301fa0c`) — *fix(nrf52840-hsm-kmod): set 0660 devnode mode, scope udev rules, add TTY ioctl/poll (#2)*
>   - **Host Management CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: Merged PR [#5 (https://github.com/gpfister/hsm-cli/pull/5)](https://github.com/gpfister/hsm-cli/pull/5) from `fix/tty-hsm-permissions-raw-serial` into `main` (Worktree/branch cleaned up)
>     - Commit: [`efc8623`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`efc8623990a6703c544c92a8be4f7ce57fbe6641`) — *fix(serial): add raw character-device fallback for /dev/tty.hsm* on ENOTTY (#5)*
>   - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `docs/fix-tty-hsm-permissions-raw-serial`
>     - Commit: [`13c7bdb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) — *docs(plan): document ADR-0037, spec, plan, and investigation for tty.hsm permissions & raw-serial fallback*
>     - Commit: [`5b00805`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) — *docs(pre-merge): document tty.hsm permissions & raw-serial feature, update index and RPi OS architecture*
> - **Branch Cleanup**: Feature branches and worktrees (`fix/tty-hsm-permissions-raw-serial`) cleanly merged and removed across `hsm-yocto-offgrid-rpi` and `hsm-cli`.
> - **Architecture Decision Records**:
>   - [[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037: Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback]]
> - **Technical Specification, Plan & Investigation**:
>   - [[Specification/Fix tty.hsm Permissions and Raw-Device TTY Compatibility|Technical Specification: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]
>   - [[Plan/Fix tty.hsm Permissions and Raw-Device TTY Compatibility Implementation Plan|Implementation Plan: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]
>   - [[features/fix-tty-hsm-permissions-raw-serial|Feature Specification: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]
>   - [[investigations/2026-12-19 - tty.hsm Permission Denied and Raw Character-Device ENOTTY|Investigation: Permission denied Opening /dev/tty.hsm* on Yocto Appliance]]
> - **Release Changelog**: [[Changelog|Workspace Release Changelog]]

### 1.0.1 Multi-Repository Git Topology

```mermaid
gitGraph
    commit id: "main (base)"
    branch "fix/tty-hsm-permissions-raw-serial (yocto)" order: 1
    checkout "fix/tty-hsm-permissions-raw-serial (yocto)"
    commit id: "ba96a96 (kmod 0660 + udev + ioctl/poll)"
    checkout main
    branch "fix/tty-hsm-permissions-raw-serial (cli)" order: 2
    checkout "fix/tty-hsm-permissions-raw-serial (cli)"
    commit id: "efc8623 (rawFilePort ENOTTY fallback)"
    checkout main
    merge "fix/tty-hsm-permissions-raw-serial (yocto)" id: "Yocto PR #2"
    merge "fix/tty-hsm-permissions-raw-serial (cli)" id: "CLI PR #5"
    branch "docs/fix-tty-hsm-permissions-raw-serial" order: 3
    checkout "docs/fix-tty-hsm-permissions-raw-serial"
    commit id: "13c7bdb (ADR-0037, spec, plan)"
    commit id: "5b00805 (pre-merge feature & index)"
    commit id: "post-merge (git-status & changelog)"
    checkout main
```

### Deliverable Components & Post-Merge Verifications
1. **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**:
   - Merged PR [#2](https://github.com/gpfister/hsm-yocto-rpi/pull/2) into `main` at [`ba96a96`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi).
   - Added `hsm_devnode()` (`0660`) with Linux 6.2+ `const struct device *` guard, `hsm_ioctl()` (`TCGETS`/`TCSETS*`/`TIOCM*`/`TIOCEXCL`/`TCFLSH`/`FIONREAD`), and `hsm_poll()` in [`nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c).
   - Scoped [`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules) with `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm"`.
2. **Host Management CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**:
   - Merged PR [#5](https://github.com/gpfister/hsm-cli/pull/5) into `main` at [`efc8623`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli).
   - Added `serialPort` interface and `ENOTTY` / `InvalidSerialPort` raw character-device fallback (`rawFilePort` with `SetReadDeadline` + `unix.Poll` and `25ms` bounded `ResetInputBuffer()`) while surfacing `EACCES`/`os.ErrPermission` immediately.
   - Verified with `go vet ./...`, `go test -count=1 ./...`, and `CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build ./cmd/gphsm`.

---

## 1.0b Merged Milestone: Declarative Kas Bundle Target Configuration & Strict RAUC Packaging Verification (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Introduction of declarative Kas bundle target configuration (`kas-bundle.yml`), BitBake task target alignment (`update-bundle`), strict error propagation, dynamic machine forwarding, and post-build `.raucb` verification in the air-gapped embedded Linux operating system ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and knowledge vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian)) successfully merged into `main`. Permanently resolves BitBake task failure `Task do_update-bundle does not exist` on `hsm-image-prod`, eliminates error-swallowing fallback logic, and ensures reliable generation of cryptographically signed RAUC A/B system update bundles.
>
> - **Lifecycle Phase**: Phase 6 Post-Merge Complete (Merged into `main`).
> - **Base Branch**: `main`
> - **Merged Pull Requests & Commits**:
>   - **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged `fix/yocto-bundle-task-target` into `main`
>     - Commit: [`ced9483`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`ced9483ce287c88b4b4443680bdae8e90dd21cee`) — *docs(bundle): document kas-bundle config, make bundle workflow, and ADR-0035 in README*
>     - Commit: [`a3a6ebc`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`a3a6ebc09e1281eb4fce9601871a29b02c885e6b`) — *fix(bundle): define kas-bundle config and refactor update-bundle packaging*
>   - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `main`
>     - Commit: [`7e03f8a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) (`7e03f8aa4a6f91745b782a03912d7be3994676e4`) — *docs(yocto): document declarative kas bundle target, ADR-0035, and update guide*
> - **Branch Cleanup**: Feature branch `fix/yocto-bundle-task-target` cleanly merged into `main`, temporary branches pruned, and working trees verified clean on `main`.
> - **Architecture Decision Records**:
>   - [[Architecture/Decisions/ADR-0035 - Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification|ADR-0035: Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification]]
> - **Technical Specification & Plan**:
>   - [[Specification/Fix BitBake do_update-bundle Task Failure During make yocto-bundle|Technical Specification]]
>   - [[Plan/Fix BitBake do_update-bundle Task Failure During make yocto-bundle Implementation Plan|Implementation Plan]]
>   - [[features/yocto-bundle-task-target|Feature Specification]]
> - **Release Changelog**: [[Changelog|Workspace Release Changelog]]
>
> ### Deliverable Components & Post-Merge Verifications
> 1. **Declarative Kas Bundle Manifest (`kas-bundle.yml`)**:
>    - Defined dedicated Kas configuration inheriting `kas-prod.yml` and targeting `update-bundle` recipe directly (`target: update-bundle`).
>    - Permanently eliminated invalid BitBake invocation `bitbake hsm-image-prod -c do_update-bundle`.
> 2. **Refactored RAUC Bundle Packaging (`scripts/create-rauc-bundle.sh`)**:
>    - Configured script to execute Kas with `kas-bundle.yml`.
>    - Added dynamic `MACHINE` environment variable pass-through (`--update "machine: ${MACHINE:-raspberrypi0-2w-64}"`).
>    - Removed silent host-level fallback (`if ! command -v kas ...; then bitbake ...`) that masked container build errors.
>    - Added post-build artifact verification checking for output `.raucb` bundle file in `build/deploy/images/${MACHINE}/` and exiting with error code 1 if missing.
> 3. **Root & Sub-Repository Makefile Alignment**:
>    - Forwarded `MACHINE=$(MACHINE)` from root and sub-repository Makefiles down to `create-rauc-bundle.sh`.
>    - Standardized `make yocto-bundle` and `make bundle` targets across machines.
> 4. **Strict Error Propagation**:
>    - Enforced `set -euo pipefail` throughout bundle generation scripts, ensuring non-zero exit codes on any BitBake or container failures.
> 5. **Architecture & Documentation Formalization**:
>    - Formalized [[Architecture/Decisions/ADR-0035 - Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification|ADR-0035: Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification]].
>    - Authored [[Specification/Fix BitBake do_update-bundle Task Failure During make yocto-bundle|Technical Specification]] and [[Plan/Fix BitBake do_update-bundle Task Failure During make yocto-bundle Implementation Plan|Implementation Plan]].
>    - Authored [[features/yocto-bundle-task-target|Feature Specification: Declarative Kas Bundle Target Configuration & Strict RAUC Packaging Verification]].
>    - Updated [[Development/Yocto Build and RAUC Update Guide|Yocto Build and RAUC Update Guide]], `hsm-yocto-offgrid-rpi/README.md`, and Vault Index (`00 - Index.md`).

---

## 1.1 Merged Milestone: Shamir Custodian Share Format with CRC32 Checksum (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Self-contained 75-character formatted custodian shares (`<index>-<64_hex_share>-<8_hex_crc32>`), fail-fast offline CRC-32 validation, and streamlined single masked prompt authentication ceremony across the host CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli)) and documentation vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian)) successfully merged into `main`. Protects hardware non-volatile retry counters against accidental lockout from transcription typos, prevents index disassociation on physical media, and maintains 100% wire-protocol invariance with nRF52840 firmware (`AT+SHARE`).
>
> - **Lifecycle Phase**: Phase 6 Post-Merge Complete (Merged into `main`).
> - **Base Branch**: `main`
> - **Merged Pull Requests & Commits**:
>   - **Host Management CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: Merged PR [#3 (https://github.com/gpfister/hsm-cli/pull/3)](https://github.com/gpfister/hsm-cli/pull/3) into `main` (Branch pruned)
>     - Commit: [`4be49c7`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`4be49c7b3efd143f4045a47c0beeb101e0840806`) — *feat(cli): introduce checksummed Shamir custodian share format with fail-fast CRC32 validation (#3)*
>   - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Merged PR [#1 (https://github.com/gpfister/hsm-obsidian/pull/1)](https://github.com/gpfister/hsm-obsidian/pull/1) into `main` (Branch pruned)
>     - Commit: [`1b038a2`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) (`1b038a249eabc0b2f90998cef827c3e14137633a`) — *docs(vault): formalize ADR-0034 and document checksummed Shamir shares (#1)*
> - **Branch Cleanup**: Both branches cleanly merged, remote and local feature branches pruned, and working trees verified clean on `main`.
> - **Architecture Decision Records**:
>   - [[Architecture/Decisions/ADR-0034 - Shamir Key Format with Embedded Index and CRC32 Checksum|ADR-0034: Shamir Key Format with Embedded Index and CRC32 Checksum]]
>   - [[Architecture/Decisions/ADR-0016 - Dual-Mode Authentication Architecture (PIN and Shamir Secret Sharing)|ADR-0016: Dual-Mode Authentication Architecture (PIN and Shamir Secret Sharing)]]
>   - [[Architecture/Decisions/ADR-0017 - Host CLI Rebranding to gphsm and PKCS11 Refactoring to libgphsm|ADR-0017: Host CLI Rebranding to gphsm and PKCS#11 Refactoring to libgphsm]]
>   - [[Architecture/Decisions/ADR-0019 - HSM Device Initialization and Dual-Mode Protocol Compatibility|ADR-0019: HSM Device Initialization and Dual-Mode Protocol Compatibility]]
> - **Technical Specification & Plan**:
>   - [[Specification/Shamir Key Format with Embedded Index and CRC32 Checksum|Technical Specification]]
>   - [[Plan/Shamir Key Format with Embedded Index and CRC32 Checksum Implementation Plan|Implementation Plan]]
>   - [[features/shamir-share-format-crc32|Feature Specification]]
> - **Release Changelog**: [[Changelog|Workspace Release Changelog]]
>
> ### Deliverable Components & Post-Merge Verifications
> 1. **Domain Logic (`internal/domain`)**:
>    - `FormatCustodianShare(index, shareHex)`: Encodes canonical 75-character `<index>-<64_hex_share>-<8_hex_crc32>` string with upper-case hex.
>    - `CalculateShareCRC32(index, shareHex)`: Computes IEEE 802.3 CRC-32 over binary slice `[uint8(index) || 32_byte_share]`.
>    - `ParseCustodianShare(input)`: Validates 75-char length, hyphen delimiters, index range $[1, 5]$, 64 hex characters, and verifies CRC-32.
>    - Sentinels: `ErrInvalidShareFormat`, `ErrInvalidCustodianIndex`, `ErrInvalidShareHex`, `ErrInvalidShareChecksum`, and `ErrRawShareDetected`.
>    - Full unit test coverage: round-trip parity, single-bit corruption detection, case-insensitivity, delimiter variations, and raw share detection.
> 2. **Turn-by-Turn Ceremonies (`internal/usecases`, `internal/ui/cli`)**:
>    - `RunTurnByTurnInit`: Outputs canonical formatted shares to custodians with backup guidance.
>    - `RunTurnByTurnAuth`: Streamlines each custodian turn to a single masked prompt (`Enter Custodian Secret Share (masked): `), performing offline CRC-32 validation before dispatching `AT+SHARE`.
>    - Hardware retry counters are invariant to invalid inputs or typos.
> 3. **Documentation & Architecture (`hsm-cli`, `hsm-obsidian`)**:
>    - `hsm-cli/README.md` updated with canonical share format and single masked prompt ceremony.
>    - Formalized ADR-0034 in vault.
>    - Authored Technical Specification, Implementation Plan, and Feature Specification.
>    - Updated Vault Index (`00 - Index.md`), Vault README (`README.md`), CLI Reference (`Development/CLI Reference.md`), Changelog (`Changelog.md`), and Git Status (`git-status.md`).

---

## 1.2 Merged Milestone: Persistent Authentication & User Account State Across Reboots (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Targeted authentication state persistence, real-time atomic credential synchronization, label-based filesystem mounting, and persistent user home directory preservation for the air-gapped embedded Linux operating system ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and workspace root orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm)) successfully merged into `main`. Retains an immutable root filesystem (`read-only-rootfs`) with an ephemeral RAM tmpfs overlay over `/etc` (`/run/overlay/etc-upper`) to prevent configuration drift and guarantee clean RAUC A/B operating system updates, while securely persisting operator credentials (`/etc/shadow`, `/etc/passwd`, `/etc/group`, `/etc/gshadow`) to `/data/etc` (mode `0700`, owner `root:root`). Automatically seeds `/data/etc` on first boot, restores valid credentials on subsequent boots with corruption fallback to prevent lockout, synchronizes changes in real time via systemd path unit (`hsm-persist-auth.path`) and oneshot service (`hsm-persist-auth.service`) with atomic POSIX staging and `sync` flush, guarantees shutdown persistence via `ExecStop` flush hook, standardizes filesystem mounts on volume labels (`LABEL=data`, `LABEL=homefs`), and preserves operator home dotfiles (`.bashrc`, `.keymap`, `.wizard_completed`) across reboots.
>
> - **Lifecycle Phase**: Phase 6 Post-Merge Complete.
> - **Base Branch**: `main`
> - **Merged Repositories & Commits**:
>   - **Air-Gapped OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged `feature/yocto-persist-auth-state` into `main`
>     - Commit: [`51fa045`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`51fa045f4af05a74408b0bb491a595b7dc05062a`) — *docs: add ADR-0032, ADR-0033, and auth persistence links to README*
>     - Commit: [`248daa4`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`248daa47cc15bb085d2f57f159dc843310878c6b`) — *feat(yocto): targeted auth persistence across reboots via /data/etc*
>   - **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged `feature/yocto-persist-auth-state` into `main`
>     - Commit: [`966b004`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`966b004c15dfb7e6cafcf92aed0947f31bb7f853`) — *docs(workspace): document targeted authentication persistence and filesystem labeling*
>   - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `main`
> - **Architecture Decision Records**:
>   - [[Architecture/Decisions/ADR-0032 - Targeted Authentication State Persistence to data-etc with Ephemeral etc OverlayFS|ADR-0032: Targeted Authentication State Persistence to /data/etc with Ephemeral /etc OverlayFS]]
>   - [[Architecture/Decisions/ADR-0033 - Real-Time Atomic Credential Synchronization and Reboot-Shutdown Flushes|ADR-0033: Real-Time Atomic Credential Synchronization and Reboot/Shutdown Flushes]]
> - **Technical Specification & Plan**:
>   - [[Specification/Persistent Authentication and User Account State Across Reboots|Technical Specification]]
>   - [[Plan/Persistent Authentication and User Account State Across Reboots Implementation Plan|Implementation Plan]]
>   - [[features/yocto-persist-auth-state|Feature Specification]]
> - **Release Changelog**: [[Changelog|Workspace Release Changelog]]
>
> ### Deliverable Components & Post-Merge Verifications
> 1. **Air-Gapped OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**:
>    - Merged into `main` at commit [`51fa045`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi).
>    - Standardized `/etc/fstab` to reference `/data` (`LABEL=data`) and `/home` (`LABEL=homefs`) by volume label instead of static partition indices.
>    - Updated `hsm-setup-volatile.sh` to check `/data` mount, seed `/data/etc` (`0700 root:root`) from base rootfs template on first boot (`0400 root:shadow` for shadow/gshadow, `0644 root:root` for passwd/group).
>    - Restored `/data/etc/*` into active `/etc` overlay on subsequent boots with strict ownership/permissions and corruption fallback to base template.
>    - Added persistent `/home` mount check (`mountpoint -q /home`), bypassing ephemeral tmpfs overlay on `/home/hsmutil` to retain operator dotfiles (`.bashrc`, `.keymap`, `.wizard_completed`).
>    - Implemented `/usr/local/bin/hsm-sync-auth.sh` for atomic synchronization using temporary files (`.<file>.tmp.$$`), `.bak` backups, POSIX `mv -f` renames, and MMC `sync` flushes.
>    - Implemented `hsm-persist-auth.path` and `hsm-persist-auth.service` with `Conflicts=shutdown.target` and `ExecStop` flush hook.
>    - Packaged all scripts and units in `recipes-core/volatile-storage/volatile-storage.bb` and enabled via systemd class.
>    - Verified syntax with `bash -n` on all scripts; verified simulated seeding, subsequent restoration, atomic sync, and corruption fallback.
> 2. **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**:
>    - Merged into `main` at commit [`966b004`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm).
>    - Updated `AGENTS.md` and `README.md` reflecting targeted authentication persistence architecture, real-time synchronization, filesystem volume labeling, and persistent home retention.
> 3. **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**:
>    - Formalized ADR-0032 and ADR-0033.
>    - Authored Technical Specification, Implementation Plan, and Feature Specification.
>    - Synchronized Note 07 (*Air-Gapped RPi HSM OS Architecture*), `00 - Index.md`, `README.md`, `Changelog.md`, and `git-status.md`.

---

## 1.3 Merged Milestone: Kernel Complete Network Stripping, Clean Sub-Repo Architecture, Environment Conditioning, and gphsm Workflow (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Advanced security hardening, sub-repository layout encapsulation, anti-forensic session protection, and tooling alignment for the air-gapped embedded Linux operating system ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and workspace root orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm)) successfully merged into `main`. Completely compiles out IPv4/IPv6 stacks (`# CONFIG_INET is not set`, `# CONFIG_IPV6 is not set`) and Netfilter packet filtering (`# CONFIG_NETFILTER is not set`, `# CONFIG_NF_TABLES is not set`) while strictly preserving `CONFIG_NET=y` and `CONFIG_UNIX=y` for local socket IPC (`systemd`, `udev`), purges user-space `nftables`, deactivates production shell history (`HISTFILE=/dev/null`, `HISTSIZE=0`, `set +o history`), conditions hostnames (`piKMS` prod vs `piKMS-dev` dev), encapsulates all Kas layer checkouts and caches inside `build/` (`build/repos`, `build/downloads`, `build/sstate-cache`), and packages `/usr/local/bin/gphsm` with the legacy `hsmutil` symlink permanently eliminated.
>
> - **Lifecycle Phase**: Phase 6 Post-Merge Complete.
> - **Base Branch**: `main`
> - **Merged Repositories & Commits**:
>   - **Air-Gapped OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged `feature/yocto-network-strip-clean-layout` into `main`
>     - Commit: [`4d403f1`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`4d403f1b94c797f53c4612fa79a07156ef0fa42d`) — *docs: update README with network stripping, history conditioning, and ADR-0028-0031 links*
>     - Commit: [`6b69035`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`6b69035dc2c6b31315271346dfa81d752c72ecec`) — *feat(yocto): strip kernel network stacks, tidy subrepo layout, condition history and hostname*
>   - **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged `feature/yocto-network-strip-clean-layout` into `main`
>     - Commit: [`4dc9461`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`4dc9461ecbc814ea34182e909cde260171b76d05`) — *docs(workspace): document kernel network stripping, encapsulated build layout, and gphsm alignment*
>   - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `main`
> - **Architecture Decision Records**:
>   - [[Architecture/Decisions/ADR-0028 - Complete Kernel Network Protocol Stripping|ADR-0028: Complete Kernel Network Protocol Stripping (Elimination of PF_INET and PF_INET6)]]
>   - [[Architecture/Decisions/ADR-0029 - Production Session History Suppression and Environment-Conditioned Hostnames|ADR-0029: Production Session History Suppression and Environment-Conditioned Hostnames]]
>   - [[Architecture/Decisions/ADR-0030 - Sub-Repository Workspace Cleanliness via Encapsulated Build Directory|ADR-0030: Sub-Repository Workspace Cleanliness via Encapsulated Build Directory]]
>   - [[Architecture/Decisions/ADR-0031 - gphsm Packaging Lifecycle and Complete Deprecation of hsmutil Symlink|ADR-0031: gphsm Packaging Lifecycle and Complete Deprecation of hsmutil Symlink]]
> - **Technical Specification & Plan**:
>   - [[Specification/Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow|Technical Specification]]
>   - [[Plan/Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow Implementation Plan|Implementation Plan]]
>   - [[features/yocto-network-strip-clean-layout|Feature Specification]]
> - **Release Changelog**: [[Changelog|Workspace Release Changelog]]
>
> ### Deliverable Components & Post-Merge Verifications
> 1. **Air-Gapped OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**:
>    - Merged into `main` at commit [`4d403f1`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi).
>    - Stripped IPv4 (`# CONFIG_INET is not set`), IPv6 (`# CONFIG_IPV6 is not set`), and Netfilter (`# CONFIG_NETFILTER is not set`, `# CONFIG_NF_TABLES is not set`) while strictly preserving `CONFIG_NET=y` and `CONFIG_UNIX=y` for local IPC.
>    - Purged user-space `nftables` and `nftables-rules` from `hsm-image-base.bb` and pruned `recipes-connectivity/nftables/`.
>    - Deactivated production shell history (`HISTFILE=/dev/null`, `HISTSIZE=0`, `set +o history`) via `/etc/profile.d/99-hsm-history.sh` in `init-wizard.bb` (`HSM_DEV_MODE=0`) while preserving standard interactive history in development.
>    - Differentiated hostname: `piKMS` in production (`hsm-image-prod.bb`) and `piKMS-dev` in development (`hsm-image-dev.bb`).
>    - Encapsulated all Kas upstream layers into `build/repos/<name>`, downloads into `build/downloads/`, and sstate into `build/sstate-cache/`.
>    - Packaged `/usr/local/bin/gphsm` via `recipes-support/gphsm/gphsm.bb` with dual local/git build workflows and permanently eliminated the legacy `hsmutil` symlink.
> 2. **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**:
>    - Merged into `main` at commit [`4dc9461`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm).
>    - Updated `AGENTS.md`, `README.md`, and `Makefile` reflecting kernel network stripping, encapsulated layout, environment hostnames, and `gphsm` CLI packaging.
> 3. **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**:
>    - Formalized ADR-0028, ADR-0029, ADR-0030, and ADR-0031.
>    - Updated Note 07 (*Air-Gapped RPi HSM OS Architecture*), Note on *Build Lifecycle and Workspace Clean Routines*, `00 - Index.md`, `README.md`, and `Changelog.md`.

---

## 1.4 Merged Milestone: HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, piKMS Hostname Standardization, and gphsm CLI Alignment (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Hardening, stealth console optimization, and CLI tooling alignment for the air-gapped embedded Linux operating system ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and workspace root orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm)) successfully merged into `main`. Enforces native Linux PAM first-login password expiration (`sp_lstchg=0`) with deduplicated setup wizard, completely deactivates U-Boot network drivers and commands (`no-net.cfg`), eliminates boot logos and suppresses HDMI console noise (`10-clean-console.conf`, `20-quiet-console.conf`), standardizes system identity to `piKMS`, and aligns application packaging to `/usr/local/bin/gphsm` with `/usr/local/bin/hsmutil` symlink.
>
> - **Lifecycle Phase**: Phase 6 Post-Merge Complete.
> - **Base Branch**: `main`
> - **Merged Repositories & Commits**:
>   - **Air-Gapped OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged `feature/yocto-hardening-clean-console` into `main`
>     - Commit: [`624b6ba`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`624b6ba9039f98338c36088b734c0391bb20773a`) — *docs: document clean console, piKMS identity, and U-Boot network deactivation in README*
>     - Commit: [`9eb816e`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`9eb816e06b3aa1e14be261bc9b251ce7839352c2`) — *feat(yocto): align CLI packaging to gphsm and standardize piKMS identity*
>     - Commit: [`e634468`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`e634468cbbe714ea8ec36ca47a61d1983796d83a`) — *feat(yocto): eliminate console chatter, suppress boot logo, and deactivate u-boot network*
>     - Commit: [`ceba76d`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`ceba76d755737bc0f7a07bfd2d2a45d06ce59828`) — *feat(yocto): enforce password change natively via shadow and deduplicate wizard*
>   - **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged `feature/yocto-hardening-clean-console` into `main`
>     - Commit: [`8487738`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`8487738798f964e15df29034696a5e83d9c47eeb`) — *docs(workspace): document piKMS appliance identity, stealth console, and gphsm CLI alignment*
> - **Architecture Decision Records**:
>   - [[Architecture/Decisions/ADR-0024 - Native Shadow PAM Password Expiration vs First-Login Wizard Deduplication|ADR-0024: Native Shadow PAM Password Expiration vs First-Login Wizard Deduplication]]
>   - [[Architecture/Decisions/ADR-0025 - Complete U-Boot Network Subsystem Deactivation in Air-Gapped Appliance|ADR-0025: Complete U-Boot Network Subsystem Deactivation in Air-Gapped Appliance]]
>   - [[Architecture/Decisions/ADR-0026 - HDMI Console Noise Suppression and Log Level Hardening|ADR-0026: HDMI Console Noise Suppression and Log Level Hardening]]
>   - [[Architecture/Decisions/ADR-0027 - Appliance Identity Standardization to piKMS and CLI Packaging Alignment to gphsm|ADR-0027: Appliance Identity Standardization to piKMS and CLI Packaging Alignment to gphsm]]
> - **Architecture & Hardware Documentation**:
>   - [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]]
>   - [[Architecture/08 - Air-Gapped Time Synchronization and Hardware RTC Architecture|08 - Time Synchronization Architecture]]
>   - [[Architecture/Build Lifecycle and Workspace Clean Routines|Build Lifecycle and Workspace Clean Routines]]
>   - [[Hardware/HW-084 DS3231 Real-Time Clock Module|HW-084 Real-Time Clock Module]]
> - **Technical Specification & Plan**:
>   - [[Specification/HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment|Technical Specification: HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment]]
>   - [[Plan/HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment Implementation Plan|Implementation Plan: HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment]]
>   - [[features/yocto-hardening-clean-console-pikms|Feature Specification: HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment]]
> - **Release Changelog**: [[Changelog|Workspace Release Changelog]]
>
> ### Deliverable Components & Post-Merge Verifications
> 1. **Air-Gapped OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**:
>    - Merged into `main` at commit [`624b6ba`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi).
>    - Enforced native PAM first-login password rotation via `sp_lstchg = 0` in `shadow_%.bbappend` and deduplicated `first-login-wizard.sh`.
>    - Deactivated U-Boot network subsystem via `no-net.cfg` (`CONFIG_NET=n`, zero network commands).
>    - Suppressed boot logo (`# CONFIG_LOGO is not set`, `logo.nologo vt.global_cursor_default=1`).
>    - Silenced console noise via `clean-console.bb` (`10-clean-console.conf` ShowStatus=no, `20-quiet-console.conf` kernel.printk = 1 1 1 1).
>    - Standardized hostname to `piKMS` in `kas-project.yml`.
>    - Packaged `/usr/local/bin/gphsm` via `recipes-support/gphsm/gphsm.bb` with `/usr/local/bin/hsmutil` symlink.
>    - Automated security assertions passed (19/19 checks in `verify-security-configs.sh` and 14/14 tests in `test-password-validator.sh`).
> 2. **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**:
>    - Merged into `main` at commit [`8487738`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm).
>    - Updated `AGENTS.md` and `README.md` reflecting `piKMS` identity, clean console, and `gphsm` CLI alignment.
>    - Updated `Makefile` help documentation.
> 3. **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**:
>    - Formalized ADR-0024, ADR-0025, ADR-0026, and ADR-0027.
>    - Synchronized `00 - Index.md`, `README.md`, `Architecture/07 - Air-Gapped RPi HSM OS Architecture.md`, `Changelog.md`, and `git-status.md`.

---

## 1.5 Merged Milestone: Yocto 6.1 (Blacksail) Upgrade, HW-084 (DS3231) RTC Integration, and Workspace Distclean Automation (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Full modernization of the air-gapped embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and workspace build orchestration successfully merged into `main`. Upgrades build manifests to Yocto Project 6.1 (`blacksail`) and BitBake 2.20, eliminates deprecated syntax (`*_OPTED_OUT`), enforces `${UNPACKDIR}` compliance, and integrates the battery-backed **HW-084 (Maxim DS3231SN)** hardware Real-Time Clock module over primary I2C-1 (Pins 1, 3, 5, 9) for high-precision air-gapped timekeeping. Establishes atomic `make distclean` and `make yocto-distclean` routines with container volume (`rpi_yocto_hsm_tmp`) purging.
>
> - **Lifecycle Phase**: Phase 6 Post-Merge Complete.
> - **Base Branch**: `main`
> - **Merged Repositories & Commits**:
>   - **Air-Gapped OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged `feature/yocto-6.1-blacksail-rtc-distclean` into `main`
>     - Commit: [`259b65c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`259b65c28e833ddca240f95c02bcfb1c1b18ca0e`) — *docs: pre-merge update for HW-084 RTC, distclean, and vault links*
>     - Commit: [`76959a2`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`76959a20305fd128a58270d7f99164c6378d6c28`) — *feat(yocto): modernize kas manifest, integrate HW-084 DS3231 RTC, and add distclean*
>   - **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged `feature/yocto-6.1-blacksail-rtc-distclean` into `main`
>     - Commit: [`37232ce`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`37232ce836d97f0805b55c804b023677f29887b1`) — *docs: pre-merge documentation update for Yocto 6.1, HW-084 RTC, and distclean*
>     - Commit: [`b337753`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`b33775327f4c70ac937e659aed471f7aea2342f0`) — *build(make): add yocto-distclean forward and hook into distclean*
> - **Branch Cleanup**: Both branches cleanly merged, local feature branch `feature/yocto-6.1-blacksail-rtc-distclean` synchronized, and working trees verified clean on `main`.
> - **Architecture Decision Records**: 
>   - [[Architecture/Decisions/ADR-0021 - Hardware I2C-1 Bus Mapping for HW-084 DS3231 RTC Module|ADR-0021: Hardware I2C-1 Bus Mapping for HW-084 DS3231 RTC Module]]
>   - [[Architecture/Decisions/ADR-0022 - RTC-Aware Informational Login Prompt with Transactional Hardware Clock Sync|ADR-0022: RTC-Aware Informational Login Prompt with Transactional Hardware Clock Sync]]
>   - [[Architecture/Decisions/ADR-0023 - Container Volume and Workspace Cache Purging during Distclean|ADR-0023: Container Volume and Workspace Cache Purging during Distclean]]
> - **Architecture & Hardware Documentation**:
>   - [[Architecture/08 - Air-Gapped Time Synchronization and Hardware RTC Architecture|08 - Time Synchronization Architecture]]
>   - [[Architecture/Build Lifecycle and Workspace Clean Routines|Build Lifecycle and Workspace Clean Routines]]
>   - [[Hardware/HW-084 DS3231 Real-Time Clock Module|HW-084 Real-Time Clock Module]]
> - **Technical Specification & Plan**:
>   - [[Specification/Yocto 6.1 Blacksail Upgrade, HW-084 DS3231 RTC Integration and Workspace Distclean|SPEC-2026-YOCTO-BLACKSAIL-RTC]]
>   - [[Plan/Yocto 6.1 Blacksail Upgrade, HW-084 DS3231 RTC Integration and Workspace Distclean Implementation Plan|PLAN-2026-YOCTO-BLACKSAIL-RTC]]
>   - [[features/yocto-blacksail-rtc-and-distclean|Feature: Yocto 6.1 (Blacksail), HW-084 (DS3231) RTC & Workspace Distclean]]
> - **Release Changelog**: [[Changelog|Workspace Release Changelog]]
>
> ### Deliverable Components & Post-Merge Verifications
> 1. **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**:
>    - Merged into `main` at commit [`259b65c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi).
>    - Validated `kas-project.yml` syntax with zero BitBake deprecation warnings.
>    - Verified kernel RTC options (`CONFIG_RTC_DRV_DS1307=y`, `CONFIG_RTC_HCTOSYS=y`, `CONFIG_I2C_BCM2835=y`) in `hardened.cfg`.
>    - Verified `ENABLE_I2C = "1"` and `dtoverlay=i2c-rtc,ds3231` in `rpi-config_%.bbappend`.
>    - Verified `i2c-tools` in `hsm-image-base.bb`.
>    - Verified transactional SUID helper `hsm-set-date.c` (syntax check and compilation).
>    - Verified `clock-setup.sh` syntax and status banner logic.
>    - Verified subrepo `make distclean` dry-run purging build, downloads, sstate-cache, layers, and volume `rpi_yocto_hsm_tmp`.
> 2. **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**:
>    - Merged into `main` at commit [`37232ce`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm).
>    - Added `yocto-distclean` target to root `Makefile` forwarding to subrepo `distclean`.
>    - Hooked `yocto-distclean` into root `distclean` pipeline.
>    - Updated root `README.md` and `AGENTS.md` with complete documentation for Yocto targets and RTC architecture.
>    - Verified `make -n yocto-distclean` and `make -n distclean`.
> 3. **Documentation Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**:
>    - Formalized ADR-0021, ADR-0022, ADR-0023, Note 08, Build Lifecycle note, and HW-084 hardware reference.
>    - Synchronized `00 - Index.md`, `README.md`, `07 - Air-Gapped RPi HSM OS Architecture.md`, `Changelog.md`, and `git-status.md`.

---

## 1.1 Merged Milestone: Retirement of Backward-Compatible Binary Symlinks and Native macOS USB Discovery (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Formal retirement of transitional build-time binary symlinks (`bin/gphsms`, `bin/hsmutil`, `bin/hsmutils`) from `hsm-cli/bin` and removal of legacy symlink references from workspace documentation and test runners successfully merged into `main`. Establishes `bin/gphsm` as the sole canonical binary executable across the workspace. Implements platform-tailored compilation: macOS builds with `CGO_ENABLED=1` linking Apple IOKit/CoreFoundation for native hardware USB discovery, while Linux and Windows builds remain 100% hermetic static binaries (`CGO_ENABLED=0`).
>
> - **Lifecycle Phase**: Phase 6 Post-Merge Complete.
> - **Base Branch**: `main`
> - **Merged Pull Requests & Commits**:
>   - **Host Administration CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: Merged PR [#2 (https://github.com/gpfister/hsm-cli/pull/2)](https://github.com/gpfister/hsm-cli/pull/2) into `main`
>     - Commit: [`7341531`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`7341531a7836365f5a896587c6aa5673ec4976c6`) — *refactor(cli): remove build-time binary symlinks and retire fallback discovery (#2)*
>   - **Workspace Root Orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged PR [#3 (https://github.com/gpfister/hsm/pull/3)](https://github.com/gpfister/hsm/pull/3) into `main`
>     - Commit: [`48d1ad9`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`48d1ad9f0868f1c8413b827cb6305a2f58e1cfec`) — *chore(workspace): remove legacy symlink references from docs and test runner (#3)*
> - **Branch Cleanup**: Both branches cleanly merged, local feature branches deleted, and working trees verified clean on `main`.
> - **Architecture Decision Record**: [[Architecture/Decisions/ADR-0020 - Retirement of Backward-Compatible Binary Symlinks and Native macOS USB Discovery|ADR-0020: Retirement of Backward-Compatible Binary Symlinks and Native macOS USB Discovery]]
> - **Reference Documentation**: [[Development/CLI Reference|CLI Reference: gphsm]]
> - **Release Changelog**: [[Changelog|Workspace Release Changelog]]
>
> ### Deliverable Components & Post-Merge Verifications
> 1. **Host Administration CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**:
>    - Merged PR: [#2](https://github.com/gpfister/hsm-cli/pull/2) into `main`
>    - Commit: [`7341531`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`7341531a7836365f5a896587c6aa5673ec4976c6`) — *refactor(cli): remove build-time binary symlinks and retire fallback discovery (#2)*
>    - Retired build-time `ln -sf` symlinks (`gphsms`, `hsmutil`, `hsmutils`) from `Makefile`.
>    - Pruned dead serial fallback discovery code (`internal/infra/serial/discovery_fallback.go`).
>    - Added platform-tailored compilation: macOS `CGO_ENABLED=1` for native IOKit USB enumeration; Linux/Windows `CGO_ENABLED=0` static hermetic binaries.
>    - Preserved in-process ergonomic CLI aliases (`gphsm devices`, `gphsm ls`, `gphsm auth`, hidden root commands).
>    - 100% test pass rate across `go test ./...` with new unit tests in `internal/infra/serial/discovery_test.go`.
> 2. **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**:
>    - Merged PR: [#3](https://github.com/gpfister/hsm/pull/3) into `main`
>    - Commit: [`48d1ad9`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`48d1ad9f0868f1c8413b827cb6305a2f58e1cfec`) — *chore(workspace): remove legacy symlink references from docs and test runner (#3)*
>    - Updated [`scripts/run_integration_tests.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/scripts/run_integration_tests.sh) to invoke `CLI_BIN="${CLI_DIR}/bin/gphsm"` exclusively, removing obsolete fallback checks for `bin/hsmutil`.
>    - Synchronized workspace root [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/README.md) and [`AGENTS.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/AGENTS.md) to document `gphsm` as canonical executable with zero references to legacy binary symlinks.
>    - Complete test suite passing 100% via `make integration-test`.

---

## 1.1 Merged Milestone: HSM Device Initialization and Dual-Mode Protocol Compatibility (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Interoperability hardening and protocol compatibility across the dual-mode HSM ecosystem successfully merged into `main`. Enables reliable device initialization in both modern and legacy firmware builds, line parser prefix unification (`+INIT:` and `+SHARE:`), typed hardware CME error code translations (41, 42, 103), end-to-end CLI integration testing in Phase C, and verified in-place streaming DFU deployment on physical hardware.
>
> - **Lifecycle Phase**: Phase 6 Post-Merge Complete.
> - **Base Branch**: `main`
> - **Merged Source Branch**: `bugfix/init-dual-mode-protocol-compat` (marked merged)
> - **Pull Requests & Merged Commits**:
>   - **Root Workspace ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged PR [#2 (https://github.com/gpfister/hsm/pull/2)](https://github.com/gpfister/hsm/pull/2) into `main`
>     - Commit: [`a963023`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`a9630231e5ba5009b4c5727e4370da03c5d0ead8`) — *test(scripts): add end-to-end CLI dual-mode init, status, and exclusivity tests to Phase C (#2)*
>   - **Host Administration CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: Merged PR [#1 (https://github.com/gpfister/hsm-cli/pull/1)](https://github.com/gpfister/hsm-cli/pull/1) into `main`
>     - Commit: [`7edc9ba`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`7edc9ba9c0fa4c3bdba309f069c4f33baba0b4f9`) — *fix(cli): add AT+INIT=1 fallback, dual-prefix parsing, and CME errors 41/42/103 (#1)*
>   - **Embedded Firmware ([`hsm-ncs-firmware`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware))**: Verified on `main`
>     - Commit: [`7f516bd`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) (`7f516bdd7bf080819e45e5bbbd2b39e58c80eca8`) — *docs(firmware): document dual-mode authentication in README*
> - **Architecture Decision Record**: [[Architecture/Decisions/ADR-0019 - HSM Device Initialization and Dual-Mode Protocol Compatibility|ADR-0019: HSM Device Initialization and Dual-Mode Protocol Compatibility]]
> - **Technical Specification**: [[Specification/HSM Device Initialization and Dual-Mode Protocol Compatibility|Technical Specification: HSM Device Initialization and Dual-Mode Protocol Compatibility]]
> - **Implementation Plan**: [[Plan/HSM Device Initialization and Dual-Mode Protocol Compatibility Implementation Plan|Implementation Plan: HSM Device Initialization and Dual-Mode Protocol Compatibility]]
> - **Feature Specification**: [[features/hsm-device-initialization-and-dual-mode-protocol-compatibility|Feature Specification: HSM Device Initialization and Dual-Mode Protocol Compatibility]]
> - **Source Issue Assessment**: [[investigations/2026-11-06 - HSM Device Initialization Failure|Issue Assessment: 2026-11-06 - HSM Device Initialization Failure]]
>
> ### Deliverable Components & Post-Merge Verifications
> 1. **Host Administration CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**:
>    - Merged PR: [#1](https://github.com/gpfister/hsm-cli/pull/1) into `main`
>    - Commit: [`7edc9ba`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`7edc9ba9c0fa4c3bdba309f069c4f33baba0b4f9`) — *fix(cli): add AT+INIT=1 fallback, dual-prefix parsing, and CME errors 41/42/103 (#1)*
>    - Capabilities: Intercepts `+CME ERROR: 8` on `AT+INIT=SHAMIR` and falls back to `AT+INIT=1`; line parsers accept both `+INIT:` and `+SHARE:`; share submission accepts `+SHARE: <count>/3 ACCEPTED,WORD="..."`; maps CME errors 41 (`ErrAlreadyConfigured`), 42 (`ErrInvalidAuthMode`), and 103 (`ErrDuplicateShare`).
>    - Verification: 100% pass across `internal/domain` unit tests.
> 2. **Root Workspace Test Harness ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**:
>    - Merged PR: [#2](https://github.com/gpfister/hsm/pull/2) into `main`
>    - Commit: [`a963023`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`a9630231e5ba5009b4c5727e4370da03c5d0ead8`) — *test(scripts): add end-to-end CLI dual-mode init, status, and exclusivity tests to Phase C (#2)*
>    - Automation: Comprehensive Phase C CLI execution steps in `scripts/run_integration_tests.sh` testing PIN initialization, duplicate init rejection, unlock, factory reset, Shamir initialization with share parsing, PIN unlock rejection in Shamir mode, and reset restoration.
>    - Verification: `make integration-test` passed 100% across Phase A (16/16 AT steps), Phase B (PKCS#11 mock), and Phase C (CLI test suite).
> 3. **Embedded Firmware Rebuild & Hardware DFU Upgrade ([`hsm-ncs-firmware`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware))**:
>    - Branch: `main` (verified at [`7f516bd`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) — `7f516bdd7bf080819e45e5bbbd2b39e58c80eca8`)
>    - Rebuilt signed production binary `zephyr.signed.bin` via sysbuild (`make firmware-build`).
>    - Verified physical in-place DFU streaming upgrade on PCA10059 dongle via `gphsm device firmware update --file ...`. Verified MCUboot slot swap, post-reboot enumeration, and operational status on hardware.

---

## 1.1 Merged Milestone: Sub-Repository Renaming to hsm-pkcs11 with libgphsm ABI Invariance (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Standardization and harmonization of the PKCS#11 sub-repository naming across the multi-repository workspace by renaming the repository to **`hsm-pkcs11`** (remote: `gpfister/hsm-pkcs11`) while strictly preserving dynamic provider library ABI compatibility (`libgphsm.dylib` / `.so` / `.dll`). Merged into `main` via PR #1 (squashed commit: `81d2cb9`), with working tree clean on `main` and all test suites passing 100%.
>
> - **Status**: Merged via Pull Request [#1 (https://github.com/gpfister/hsm/pull/1)](https://github.com/gpfister/hsm/pull/1)
> - **Base Branch**: `main`
> - **Merged Source Branch**: `task/rename-subrepo-hsm-pkcs11` (squashed commit: [`81d2cb9`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))
> - **Branch Cleanup**: Local and remote `task/rename-subrepo-hsm-pkcs11` deleted and pruned
> - **Root Commit on main**: [`81d2cb9`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`81d2cb9`) — *chore(workspace): standardize PKCS#11 sub-repo to hsm-pkcs11 (#1)*
> - **Architecture Decision Record**: [[Architecture/Decisions/ADR-0018 - Sub-Repository Renaming to hsm-pkcs11 with libgphsm ABI Invariance|ADR-0018: Sub-Repository Renaming to hsm-pkcs11 with libgphsm ABI Invariance]]
> - **Implementation Plan**: [[Plan/Sub-Repository Renaming to hsm-pkcs11 Implementation Plan|Sub-Repository Renaming to hsm-pkcs11 Implementation Plan]]
> - **Technical Specification**: [[Specification/Sub-Repository Renaming to hsm-pkcs11|Sub-Repository Renaming to hsm-pkcs11 Specification]]
> - **Feature Specification**: [[features/subrepo-rename-hsm-pkcs11|Sub-Repository Renaming to hsm-pkcs11 Feature Note]]
>
> ### Deliverable Components & Post-Merge Actions
> 1. **GitHub Remote Rename**:
>    - Renamed repository on GitHub from `gpfister/hsm-libpkcs11` to `gpfister/hsm-pkcs11`.
>    - Reconfigured origin remote URL in [`hsm-pkcs11`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-pkcs11) to `git@github.com:gpfister/hsm-pkcs11.git`.
> 2. **Local Filesystem Relocation**:
>    - Renamed directory `libgphsm/` &rarr; `hsm-pkcs11/`.
>    - Confirmed presence of `hsm-pkcs11/` and absence of `libgphsm/`.
> 3. **Root Workspace Automation Synchronization**:
>    - [`Makefile`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/Makefile): Updated `SUBREPOS` and `LIBPKCS11_DIR := hsm-pkcs11`.
>    - [`.gitignore`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/.gitignore): Added `/hsm-pkcs11/` exclusion while retaining legacy entries for backward compatibility.
>    - [`scripts/worktree.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/scripts/worktree.sh): Updated `SUBREPOS` array to include `hsm-pkcs11`.
>    - [`scripts/run_integration_tests.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/scripts/run_integration_tests.sh): Updated `P11_DIR` variable to `${WORKSPACE_ROOT}/hsm-pkcs11`.
> 4. **Workspace Documentation Alignment**:
>    - [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/README.md) and [`AGENTS.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/AGENTS.md) synchronized to reference `hsm-pkcs11/`.
> 5. **Strict ABI Invariance Maintained**:
>    - Output dynamic library remains `libgphsm.dylib` (macOS), `libgphsm.so` (Linux), `libgphsm.dll` (Windows).
>    - CMake project definition `project(libgphsm C)` and target properties (`OUTPUT_NAME "gphsm"`, `PREFIX "lib"`) completely untouched.
>    - 100% test pass rate across `make libpkcs11-build`, `make libpkcs11-test`, and `make integration-test`. Fast-forward merged into `main`. Clean working trees.

---

## 1.1 Merged Milestone: HSM Dual-Mode Authentication, CLI Renaming (gphsm), and PKCS#11 Refactoring (libgphsm) (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Multi-repository delivery of HSM dual-mode authentication, host CLI rebranding (`gphsm`), pure-Go PAM pwquality password validation, and PKCS#11 provider refactoring (`libgphsm`) successfully fast-forward merged into `main` across all target repositories. All working trees are clean on `main`, with 100% test passage achieved across firmware CTest, CLI unit tests, and the end-to-end multi-phase integration test suite (`make integration-test`).
>
> - **Architecture Decision Records**:
>   - [[Architecture/Decisions/ADR-0016 - Dual-Mode Authentication Architecture (PIN and Shamir Secret Sharing)|ADR-0016: Dual-Mode Authentication Architecture (PIN and Shamir Secret Sharing)]]
>   - [[Architecture/Decisions/ADR-0017 - Host CLI Rebranding to gphsm and PKCS11 Refactoring to libgphsm|ADR-0017: Host CLI Rebranding to gphsm and PKCS#11 Refactoring to libgphsm]]
> - **Implementation Plan**: [[Plan/HSM Dual-Mode Authentication, CLI Renaming (gphsm), and PKCS11 Refactoring Implementation Plan|HSM Dual-Mode Authentication, CLI Renaming (gphsm), and PKCS#11 Refactoring Implementation Plan]]
> - **Technical Specification**: [[Specification/HSM Dual-Mode Authentication, CLI Renaming (gphsm), and PKCS11 Refactoring|HSM Dual-Mode Authentication, CLI Renaming (gphsm), and PKCS#11 Refactoring]]
> - **Feature Specification**: [[features/dual-mode-auth-gphsm-and-libgphsm-refactoring|Dual-Mode Authentication, CLI Rebranding (gphsm) & PKCS#11 Refactoring (libgphsm)]]
> - **Release Changelog**: [[Changelog#merged-2026-11-05-hsm-dual-mode-authentication-cli-renaming-gphsm-and-pkcs11-refactoring-libgphsm-merged-into-main|Workspace Release Changelog]]
>
> ### Merged Branches & Commits Summary
> - **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**:
>   - Merged branch `task/dual-mode-workspace-alignment` &rarr; `main` (`58b82c0..2848d50`)
>   - Commits:
>     - [`0907c44`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) — *feat(workspace): align root makefile, mock pty, and test harness for dual-mode auth and libgphsm*
>     - [`2848d50`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) — *docs(workspace): update root README and AGENTS.md for gphsm, libgphsm, and dual-mode auth*
> - **Firmware Subsystem ([`hsm-ncs-firmware`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware))**:
>   - Merged branch `feature/dual-mode-auth` &rarr; `main` (`e03c9bb..7f516bd`)
>   - Commits:
>     - [`f30484f`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) — *feat(firmware): implement dual-mode authentication in keystore and AT protocol*
>     - [`7f516bd`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) — *docs(firmware): document dual-mode authentication in README*
> - **Host CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**:
>   - Merged branch `feature/gphsm-dual-mode` &rarr; `main` (`6c8781c..14ea65f`)
>   - Commits:
>     - [`14ea65f`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) — *feat(cli): rebrand to gphsm, add dual-mode auth, pwquality PIN validation, and purge p11*
> - **PKCS#11 Provider ([`libgphsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/libgphsm))**:
>   - Merged branch `task/rename-libgphsm-dual-mode` &rarr; `main` (`9c54759..d25adea`)
>   - Commits:
>     - [`13749e3`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/libgphsm) — *feat(p11): rename to libgphsm, add dual-mode authentication, and CKF_PROTECTED_AUTHENTICATION_PATH*
>     - [`d25adea`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/libgphsm) — *docs(p11): align protocol ID reference with ADR-0013 in README*
> - **Obsidian Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**:
>   - Synchronized on `main` (`HEAD`), clean working tree.
>
> ### 1.0.1 Subsystem Delivery Summary
>
> 1. **Firmware (`hsm-ncs-firmware`)**:
>    - Implemented `auth_method_t` (`NONE`, `PIN`, `SHAMIR`) with persistent NVS storage.
>    - Up to 64-byte PINs with 16-byte random salt and SHA-256 hash storage.
>    - Dedicated initialization endpoints: `AT+INIT=PIN,<pin>` and `AT+INIT=SHAMIR` with re-initialization guards (`+CME ERROR: 41`).
>    - Comprehensive status output via `AT+STATUS?` (`CONFIGURED`, `AUTH`, `METHOD`, `RETRIES`, `KEYCOUNT`).
>    - Mutual exclusivity enforcement between `AT+AUTH` and `AT+SHARE` (`+CME ERROR: 42`).
>    - Zeroization in `AT+RESET` / `AT+FACTORYRESET` resetting salt, hash, keys, and restoring unconfigured state.
> 2. **PKCS#11 Provider Library (`libgphsm`)**:
>    - Renamed from `hsm-libpkcs11` / `libnrf52840_pkcs11` to `libgphsm` emitting `libgphsm.{dylib,so,dll}`.
>    - Added dual-mode token flags: sets `CKF_PROTECTED_AUTHENTICATION_PATH` in Shamir mode.
>    - Adapted `C_Login` to recognize external pre-authentication (`AUTH == 1`) in Shamir mode without requiring in-band PIN entry.
>    - Clean CMake and Makefile integration with updated CTest mock suite.
> 3. **Host CLI (`hsm-cli`)**:
>    - Rebranded to `gphsm` with backward-compatible `hsmutil` and `hsmutils` symlinks.
>    - Dual-mode initialization wizard (`gphsm device init`) with interactive TTY prompts for PIN vs Shamir mode.
>    - Pure-Go `pam_pwquality` validation enforcing Yocto appliance password complexity.
>    - Auto-detecting `gphsm unlock` (alias `auth`) handling PIN prompts and custodian share ceremonies.
>    - Purged internal `p11` diagnostic commands and dynamic PKCS#11 loaders.
>    - Homogeneous migration validation ensuring `source.METHOD == target.METHOD`.
> 4. **Root Workspace & Multi-Repository Test Harness**:
>    - Makefile targets aligned (`cli-build`, `libpkcs11-build`, `libpkcs11-test`, `make integration-test`).
>    - `scripts/mock_hsm_pty.py` updated to support dual-mode initialization, mutual exclusivity, and extended status responses.
>    - `scripts/run_integration_tests.sh` and `scripts/test_at_client.py` updated to test dual-mode auth paths across all components.
>    - End-to-end integration test suite passing 100% (16/16 AT checks, PKCS#11 mock runner, and `gphsm` CLI tests).
>
> ### 1.0.2 Multi-Repository Git Topology
>
> ```mermaid

gitGraph
    commit id: "Workspace Align"
    branch "task/dual-mode-workspace-alignment" order: 1
    checkout "task/dual-mode-workspace-alignment"
    commit id: "0907c44 (Root test harness)"
    commit id: "2848d50 (Root docs)"
    checkout main
    branch "feature/dual-mode-auth" order: 2
    checkout "feature/dual-mode-auth"
    commit id: "f30484f (Firmware keystore)"
    commit id: "7f516bd (Firmware docs)"
    checkout main
    branch "feature/gphsm-dual-mode" order: 3
    checkout "feature/gphsm-dual-mode"
    commit id: "14ea65f (CLI gphsm & pwquality)"
    checkout main
    branch "task/rename-libgphsm-dual-mode" order: 4
    checkout "task/rename-libgphsm-dual-mode"
    commit id: "13749e3 (libgphsm & p11 mode)"
    commit id: "d25adea (libgphsm docs)"
    checkout main
    merge "feature/dual-mode-auth" id: "7f516bd (Firmware main)"
    merge "feature/gphsm-dual-mode" id: "14ea65f (CLI main)"
    merge "task/rename-libgphsm-dual-mode" id: "d25adea (libgphsm main)"
    merge "task/dual-mode-workspace-alignment" id: "2848d50 (Root main)"
    commit id: "Phase 6 Complete"
```

---

## 1.1 Merged Milestone: HSM CLI Restructuring, Static Compilation, Bubble Tea UX & PKCS#11 Equivalence (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Post-Merge Milestone**: Comprehensive restructuring of `hsmutil` host management CLI successfully merged into `main` in [`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli).
>
> - **Repository**: [`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli)
> - **Source Branch**: `feature/cli-restructuring-bubbletea-pkcs11`
> - **Target Branch**: `main`
> - **Merge Status**: Fast-forward merged (`189c7fd..6c8781c`)
> - **Working Tree**: Clean across all repositories
> - **Verification**: `go test ./...` passed cleanly 100% across all packages
> - **HEAD Commit**: [`6c8781c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (*feat(cli): restructure commands under device, add static build, bubble tea UX, and pkcs11 parity*)
>
> - **Feature Note**: [[features/cli-restructuring-bubbletea-pkcs11|HSM CLI Restructuring, Static Compilation, Bubble Tea UX & PKCS#11 Equivalence]]
> - **Technical Specification**: [[Specification/HSM CLI Restructuring, Static Compilation, Bubble Tea UX, and PKCS11 Equivalence|Technical Specification: HSM CLI Restructuring, Static Compilation, Bubble Tea UX, and PKCS#11 Equivalence]]
> - **Implementation Plan**: [[Plan/HSM CLI Restructuring, Static Compilation, Bubble Tea UX, and PKCS11 Equivalence Implementation Plan|Implementation Plan: HSM CLI Restructuring, Static Compilation, Bubble Tea UX, and PKCS#11 Equivalence]]
> - **Architecture Decision Record**: [[Architecture/Decisions/ADR-0015 - HSM CLI Restructuring, Static Compilation, Bubble Tea UX, and PKCS11 Equivalence|ADR-0015: HSM CLI Restructuring, Static Compilation, Bubble Tea UX, and PKCS#11 Equivalence]]
> - **CLI Reference**: [[Development/CLI Reference|CLI Reference (hsmutil)]]
> - **Release Changelog**: [[Changelog#merged-2026-11-05-hsm-cli-restructuring-static-compilation-bubble-tea-ux-pkcs11-equivalence-merged-into-main|Workspace Release Changelog]]
>
> ### Key Deliverables in `hsm-cli` (Commit `6c8781c`):
> 1. **Resource Command Hierarchy**: Reorganized commands under `hsmutil device <list|info|init|lock|reset|status|migrate|firmware>` and `hsmutil key <list|generate|pubkey|sign|migrate>`.
> 2. **Backward Compatibility**: Preserved legacy root commands (`info`, `reset`, `lock`, `init`, `status`, `firmware`, `auth`) as hidden aliases on `rootCmd`.
> 3. **Ergonomic Aliases**: Added visible alias `hsmutil devices -> hsmutil device list` and build-time symlink `bin/hsmutils -> bin/hsmutil`.
> 4. **Pruned Dead Code**: Removed unmaintained `hsmutil tui`, `hsmutil test`, and `internal/ui/tui/`.
> 5. **Renamed Auth**: Renamed `auth` to `unlock` with `auth` as convenience alias.
> 6. **Terminology Neutrality**: Replaced `nrf52840` references with generic HSM USB Key / device across all user-facing CLI text and help messages.
> 7. **Bubble Tea Micro-Components**: Integrated `bubbles/textinput` (masked password bullets `••••••`) and `bubbles/progress` (gradient DFU transfer bar) with automatic TTY detection and clean headless fallback.
> 8. **Static Binary Compilation**: Enforced `CGO_ENABLED=0` across all Makefile targets for zero-dependency portability.
> 9. **PKCS#11 Parity**: Full equivalence matrix and GAP analysis against OpenSC `pkcs11-tool`.

---

## 1.2 Merged Milestone: Documentation Terminology Generalization (Phase 6 Post-Merge Complete)

> [!NOTE]
> **Merged Milestone**: All 6 repositories have been merged into `main`. The task branch `task/generalize-doc-terminology` has been merged and local task branches pruned across all repositories. Documentation terminology is standardized on generic **Hardware Security Module (HSM)** and **HSM USB Key / Dongle** per [[Architecture/Decisions/ADR-0014 - Documentation Terminology Generalization to Generic HSM USB Key|ADR-0014]], while explicitly preserving firmware target hardware scoping in [`hsm-ncs-firmware`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) (Nordic Semiconductor nRF52840 USB Dongle `PCA10059`) and non-breaking machine-readable identifiers (`libnrf52840_pkcs11.*`, `NRF52840_HSM_*`, `nrf52840-hsm-kmod`). Working trees are clean across all repositories.
>
> - **Feature Note**: [[features/documentation-terminology-generalization|Documentation Terminology Generalization]]
> - **Implementation Plan**: [[Plan/Documentation Terminology Generalization Implementation Plan|Documentation Terminology Generalization Implementation Plan]]
> - **Architecture Decision Record**: [[Architecture/Decisions/ADR-0014 - Documentation Terminology Generalization to Generic HSM USB Key|ADR-0014: Documentation Terminology Generalization to Generic HSM USB Key]]
> - **Changelog Entry**: [[Changelog#merged-2026-11-05-documentation-terminology-generalization-to-generic-hsm-usb-key-merged-into-main|Workspace Release Changelog]]

### Delivered Commits Across All 6 Repositories:

1. **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**:
   - **Commit**: [`af2d24e`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`af2d24e`) — *docs: generalize root documentation terminology*
   - **Files**: [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/README.md), [`AGENTS.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/AGENTS.md)
   - **Status**: Merged into `main`, clean working tree

2. **Firmware Subsystem ([`hsm-ncs-firmware`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware))**:
   - **Commit**: [`e03c9bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) (`e03c9bb`) — *docs(firmware): generalize title and clarify PCA10059 hardware target support*
   - **Files**: [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware/README.md)
   - **Status**: Merged into `main`, clean working tree

3. **Host CLI & TUI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**:
   - **Commit**: [`189c7fd`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`189c7fd`) — *docs: generalize HSM device terminology and update utility title*
   - **Files**: [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/README.md)
   - **Status**: Merged into `main`, clean working tree

4. **PKCS#11 Provider Library ([`hsm-libpkcs11`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-libpkcs11))**:
   - **Commit**: [`9c54759`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-libpkcs11) (`9c54759`) — *docs: generalize terminology in README.md*
   - **Files**: [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-libpkcs11/README.md)
   - **Status**: Merged into `main`, clean working tree

5. **Air-Gapped OS Appliance ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**:
   - **Commit**: [`28925aa`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`28925aa`) — *docs: generalize README terminology to HSM USB key and appliance*
   - **Files**: [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/README.md)
   - **Status**: Merged into `main`, clean working tree

6. **Central Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**:
   - **Commits**: [`682fbfc`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) (`682fbfc`), [`f1d5a7c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) (`f1d5a7c`), and [`e91555a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) (`e91555a`) — *docs: generalize documentation terminology, add README, pre-merge tidy-up, and post-merge status tracking*
   - **Files**: [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian/README.md), [`00 - Index.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian/00%20-%20Index.md), [`Architecture/System Architecture.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian/Architecture/System%20Architecture.md), [`Architecture/Decisions/ADR-0014 - Documentation Terminology Generalization to Generic HSM USB Key.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian/Architecture/Decisions/ADR-0014%20-%20Documentation%20Terminology%20Generalization%20to%20Generic%20HSM%20USB%20Key.md), [`Plan/Documentation Terminology Generalization Implementation Plan.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian/Plan/Documentation%20Terminology%20Generalization%20Implementation%20Plan.md), [`features/documentation-terminology-generalization.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian/features/documentation-terminology-generalization.md)
   - **Status**: Merged into `main`, clean working tree

---

## 1.1 Sub-Repository: `rpi-z2w-yocto-hsm`

- **Repository Path**: [`rpi-z2w-yocto-hsm/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm)
- **Active Branch**: `main` (Merged from `task/upgrade-yocto-6.1-blacksail`)
- **Latest Commit**: [`3f067b9`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) (`3f067b901231e3c643c32c44418ac35be4d5d968`) — *Merge branch 'task/upgrade-yocto-6.1-blacksail' into main (messy branch)*
- **Merge Status**: **Phase 6 Post-Merge Complete (v0.5.0-alpha)**
- **Cumulative Diff**: 43 files changed, 785 insertions(+), 83 deletions(-)
- **Branch Commits (Merged)**:
  - [`3f067b9`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *Merge branch 'task/upgrade-yocto-6.1-blacksail' into main (messy branch)*
  - [`65762cb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *fix(scripts): add cache sanity guard for corrupted git bare clones in run-kas.sh*
  - [`aee860a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *docs: synchronize README directory layout, verification suites, and ADR cross-references*
  - [`5155f4c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *feat(yocto): implement boot visibility, u-boot hardening, and hsmutil password security policy*
  - [`3634d7a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *docs: update for Yocto 6.1 blacksail*
  - [`7d52c9b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *nrf52840-hsm-kmod: Linux 6.12 llseek compatibility*
  - [`fc8259a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *meta-hsm-os: migrate to UNPACKDIR, drop debug-tweaks*
  - [`d15e5c5`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *meta-hsm-os: internalize RPi RAUC A/B integration, layer compat blacksail*
  - [`515ff0c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *build: move kas layers to Yocto 6.1 blacksail (openembedded-core/bitbake/meta-yocto)*
- **Feature Notes**:
  - [[features/yocto-boot-visibility-and-password-policy|Yocto Boot Visibility & Password Policy]]
  - [[features/uncompressed-img-disk-image-output|Uncompressed Disk Image .img Output]]
  - [[features/uncompressed-wic-image-and-sd-flash-tooling|Uncompressed WIC Image Generation & SD Flash Tooling Alignment]]
- **Specifications & Implementation Plans**:
  - [[Specification/Yocto Dev-Prod Boot Visibility, U-Boot Hardening, and Password Policy|Specification: Yocto Dev-Prod Boot Visibility, U-Boot Hardening, and Password Policy]]
  - [[Plan/Yocto Dev-Prod Boot Visibility, U-Boot Hardening, and Password Policy Implementation Plan|Plan: Yocto Dev-Prod Boot Visibility, U-Boot Hardening, and Password Policy]]
  - [[Specification/Yocto 6.1 Blacksail Upgrade|Specification: Yocto 6.1 Blacksail Upgrade]]
  - [[Plan/Yocto 6.1 Blacksail Upgrade Implementation Plan|Plan: Yocto 6.1 Blacksail Upgrade]]
- **Architecture Decision Records (ADRs)**:
  - [[Architecture/Decisions/ADR-0007 - Decompose Poky into openembedded-core meta-yocto and bitbake|ADR-0007: Decompose Poky into openembedded-core, meta-yocto and bitbake]]
  - [[Architecture/Decisions/ADR-0008 - Internalize RPi RAUC Integration into meta-hsm-os|ADR-0008: Internalize RPi RAUC Integration into meta-hsm-os]]
  - [[Architecture/Decisions/ADR-0009 - Kernel Driver llseek Version Guard and UNPACKDIR Migration|ADR-0009: Kernel Driver llseek Guard & UNPACKDIR Migration]]
  - [[Architecture/Decisions/ADR-0010 - Kernel Boot Console Multiplexing and Command Line Specialization|ADR-0010: Kernel Boot Console Multiplexing & Command Line Specialization]]
  - [[Architecture/Decisions/ADR-0011 - Silent Non-Interactive U-Boot Bootloader Hardening|ADR-0011: Silent Non-Interactive U-Boot Bootloader Hardening]]
  - [[Architecture/Decisions/ADR-0012 - PAM pwquality Password Complexity and Expiration Policy|ADR-0012: PAM pwquality Password Complexity & Expiration Policy]]
- **Architecture Note**: [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]]
- **Operational Guide**: [[Development/Yocto Build and RAUC Update Guide|Yocto Build and RAUC Update Guide]]
- **Verification Status (PASSED)**:
  - Acceptance criteria AC-1 through AC-6: 100% satisfied.
  - Password validator test suite (`./scripts/test-password-validator.sh`): **14/14 tests passed**.
  - Security configuration verifier (`./scripts/verify-security-configs.sh`): **19/19 checks passed**.
  - BitBake recipe syntax: **0 parse errors** across all recipes.
- **Implemented Components & Remediation**:
  - **Uncompressed Disk Image `.img` Output (`f4adf0b`)**:
    - Replaced `wic` with `img` in `IMAGE_FSTYPES = "tar.bz2 img wic.bz2 wic.bmap"` in `kas-project.yml`.
    - Defined `IMAGE_TYPEDEP:img = "wic"` and `IMAGE_CMD:img` in `kas-project.yml` and `hsm-image-base.bb` to rename the generated `.wic` output to `.img` and remove the `.wic` symlink, leaving zero stale `.wic` files in `DEPLOY_DIR_IMAGE`.
    - Added `*.img` to `.gitignore` and updated `scripts/flash-sd.sh` and `README.md` to reference `.img`.
  - **Uncompressed WIC Image Generation & SD Flash Tooling Alignment (`b99899f`)**:
    - Updated `scripts/flash-sd.sh` and `README.md` to reference `build/deploy/images/raspberrypi0-2w-64/` instead of `build/tmp/deploy/images/...`.
    - Added host OS detection (`uname -s`) in `scripts/flash-sd.sh` to select macOS BSD `dd` flags (`bs=4m status=progress`) on `Darwin` and GNU coreutils `dd` flags (`bs=4M status=progress conv=fsync`) on `Linux`.
  - **U-Boot Device Tree Handoff & Bootargs Fix**:
    - Replaced failed `load mmc 0:1 ${fdt_addr_r} booti.dtb` with direct pass of firmware pointer `${fdt_addr}` to `booti`, preserving VideoCore GPU hardware overlays (`disable-bt`, `disable-wifi`, `dwc2`).
    - Added `fdt addr ${fdt_addr} && fdt get value bootargs /chosen bootargs` in `boot.cmd.in` to initialize serial console and kernel parameters from `cmdline.txt`.
    - Configured slot-specific kernel loading from `/boot/Image` on `${BOOT_DEV}` (`mmc 0:2` / `mmc 0:3`) with fallback to `mmc 0:1`.
  - **Dual-Slot WIC Layout**:
    - Configured `WKS_FILE = "sdimage-dual-raspberrypi.wks.in"` in `kas-project.yml` providing Partition 1 (`boot`), Partition 2 (`rootfs_A`), and Partition 3 (`rootfs_B`).
  - **Declarative Kas Build Configurations**: `kas-project.yml` (Scarthgap 5.0 layers), `kas-dev.yml` (development tweaks, sudo), `kas-prod.yml` (production hardening, quiet kernel, locked root).
  - **Out-of-Tree Driver (`nrf52840-hsm-kmod`)**:
    - Character driver matching USB `0x1209:0x0001` extracting device BLE address.
    - Blacklisted generic ACM driver (`blacklist-cdc-acm.conf`).
    - Exposes deterministic `/dev/tty.hsm<ble_address><port>` nodes with `/dev/tty.hsm` symlink and `0660` permissions owned by group `dialout`.
    - In production mode: strictly binds AT command interface (`cdc_acm_uart1`) and suppresses debug logger interface (`cdc_acm_uart0`).
  - **Kernel Defconfig Hardening & Device Tree Overlays**:
    - `hardened.cfg`: completely removes wireless (`CFG80211=n`, `BT=n`), Ethernet, USB network drivers, and userspace GPIO sysfs.
    - Memory hardening: `CONFIG_SECURITY=y`, `CONFIG_HARDENED_USERCOPY=y`, `CONFIG_FORTIFY_SOURCE=y`, `CONFIG_STRICT_KERNEL_RWX=y`, `CONFIG_RANDOMIZE_BASE=y`.
    - `rpi-config_%.bbappend`: disables onboard WiFi/Bluetooth (`disable-wifi`, `disable-bt`), enables DWC2 USB host mode (`dtoverlay=dwc2,dr_mode=host`) for Waveshare USB HAT (B), and enables HDMI force hotplug (`hdmi_force_hotplug=1`, `hdmi_drive=2`).
  - **Packet Filter Firewall (`nftables`)**:
    - Unconditional default drop policy across input, forward, and output chains (`nftables.conf`).
  - **Volatile Storage & RAM Overlays**:
    - `volatile-storage` service mounts `tmpfs` on `/media`, `overlayfs` on `/etc` (`/run/overlay/etc-upper`), and `tmpfs` on `/home/hsmutil`.
    - Allows volatile runtime operations (like `passwd`) without modifying the read-only flash rootfs.
  - **Silent Journald Configuration**:
    - Production: `Storage=none` with all console/syslog/kmsg forwards disabled.
    - Development: `Storage=volatile` with 64 MB RAM limit.
  - **User Management & Login Wizard**:
    - `hsmutil-user.bb`: dedicated unprivileged `hsmutil` user with groups `users`, `dialout`, `tty`, `storage`.
    - Production image locks superuser (`usermod -L root;`); dev image configures password `root` and sudo.
    - First-login setup wizard (`first-login-wizard.sh`): forced password reset, interactive keyboard selection (`loadkeys`), and UTC timezone standard.
    - Interactive login clock prompt (`clock-setup.sh`) backed by setuid root C helper (`hsm-set-date`), allowing unprivileged time calibration without sudo.
  - **USB Mass Storage Automount & Offline RAUC Updates**:
    - `usb-mount.sh` automatically mounts FAT32/ext4 partitions under `/media/usb-*` with ownership `hsmutil:storage`.
    - Detects `*.raucb` update bundles and automatically triggers `rauc-usb-autoinstall.service`.
    - Dual-slot A/B partition management with U-Boot boot counter and watchdog fallback.
  - **Automation Scripts**: `scripts/run-kas.sh`, `scripts/flash-sd.sh`, `scripts/generate-rauc-keys.sh`, `scripts/create-rauc-bundle.sh`.
- **Root Makefile Targets**:
  - `make yocto-build-dev` — builds development image (`hsm-image-dev`).
  - `make yocto-build-prod` — builds production air-gapped image (`hsm-image-prod`).
  - `make yocto-bundle` — creates signed RAUC update bundle (`.raucb`).
  - `make yocto-shell` — interactive Kas shell inside build container.
  - `make yocto-clean` — cleans build artifacts.

### 1.1.1 Verified Yocto Development Image Build & Deployed Artifacts

The containerized Kas build workflow for the development image has been executed and verified:
- **Build Target**: `hsm-image-dev` for machine `raspberrypi0-2w-64`
- **BitBake Execution**: **5,844 tasks attempted and succeeded** (zero build errors, zero task failures)
- **Deployed Artifacts** in [`rpi-z2w-yocto-hsm/build/deploy/images/raspberrypi0-2w-64/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/build/deploy/images/raspberrypi0-2w-64):
  - `hsm-image-dev-raspberrypi0-2w-64.rootfs.img` $\rightarrow$ `hsm-image-dev-raspberrypi0-2w-64.rootfs-20261105103859.img` (**1.6 GB**): Uncompressed raw bootable SD image with dual-slot A/B partition topology and U-Boot (`noStaleWicFiles: true`).
  - `hsm-image-dev-raspberrypi0-2w-64.rootfs.wic.bz2` $\rightarrow$ `hsm-image-dev-raspberrypi0-2w-64.rootfs-20261105103859.wic.bz2` (**168 MB**): Compressed raw bootable SD image with dual-slot A/B partition topology and U-Boot.
  - `hsm-image-dev-raspberrypi0-2w-64.rootfs.wic.bmap` $\rightarrow$ `hsm-image-dev-raspberrypi0-2w-64.rootfs-20261105103859.wic.bmap` (**8.0 KB**): Fast block map file for accelerated flashing.
  - `hsm-image-dev-raspberrypi0-2w-64.rootfs.tar.bz2` $\rightarrow$ `hsm-image-dev-raspberrypi0-2w-64.rootfs-20261105103859.tar.bz2` (**73 MB**): Rootfs compressed tarball with hardened configs and `hsmutil`.
  - Kernel Device Tree Overlays & Boot Files:
    - `disable-bt.dtbo` (**1.0 KB**): Disables onboard Broadcom Bluetooth controller at boot.
    - `disable-wifi.dtbo` (**387 B**): Disables onboard Broadcom SDIO WiFi interface at boot.
    - `dwc2.dtbo` (**801 B**): Configures DWC2 USB host mode for Waveshare USB HAT (B).
    - `bcm2710-rpi-zero-2.dtb` (**33.7 KB**): Compiled device tree blob for Raspberry Pi Zero 2 W SoC.
    - `boot.scr` (**1.3 KB**): U-Boot boot script for A/B slot selection and fallback.
- **Flashing Procedures**:
  - Direct raw flasher: `./scripts/flash-sd.sh build/deploy/images/raspberrypi0-2w-64/hsm-image-dev-raspberrypi0-2w-64.rootfs.img <target_device>`
  - Direct streaming flasher: `./scripts/flash-sd.sh build/deploy/images/raspberrypi0-2w-64/hsm-image-dev-raspberrypi0-2w-64.rootfs.wic.bz2 <target_device>`
  - High-speed block copy: `sudo bmaptool copy --bmap build/deploy/images/raspberrypi0-2w-64/hsm-image-dev-raspberrypi0-2w-64.rootfs.wic.bmap build/deploy/images/raspberrypi0-2w-64/hsm-image-dev-raspberrypi0-2w-64.rootfs.img <target_device>`

---

## 1.2 Sub-Repository: `nrf52840-hsm-firmware`

- **Repository Path**: [`nrf52840-hsm-firmware/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware)
- **Active Branch**: `feature/at-dfu-support`
- **Source Branch (Merged)**: `bugfix/macos-cdc-acm-enumeration`
- **Merge Status**: **Phase 6 Post-Merge Complete** (Fast-forward merged: `7aa1d2b..1d76b0d`)
- **HEAD Commit**: [`1d76b0d`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) (`1d76b0db6ff676b763ecaa82a20ca8817343468d`) — *docs(firmware): update README with CDC-ACM AT protocol descriptor standardization (ADR-0013)*
- **Merged Commits**:
  - [`1d76b0d`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) (`1d76b0db6ff676b763ecaa82a20ca8817343468d`) — *docs(firmware): update README with CDC-ACM AT protocol descriptor standardization (ADR-0013)*
  - [`0e7361b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) (`0e7361b269f56090f981bfbd786a9bdd92a6e00e`) — *fix(usb): standard CDC-ACM AT protocol descriptors for macOS dual enumeration (ADR-0013)*
  - [`7aa1d2b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) (`7aa1d2beff9ba524479bd7c70eb4f9cfb27490a9`) — *feat(dfu): add AT+DFU_INFO?, AT+DFU_CHUNK, and AT+DFU_APPLY firmware handlers*
- **Lifecycle Phase**: **Phase 6 Post-Merge Complete**
- **Working Tree**: **Clean**
- **Delivered Changes**:
  - [`firmware/app/src/usb_serial.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/firmware/app/src/usb_serial.c): Standardized Interface 2 descriptor `bInterfaceProtocol` and IAD `bFunctionProtocol` to `0x01` (ITU-T V.250 AT command protocol), restoring simultaneous `/dev/cu.usbmodem*1` and `/dev/cu.usbmodem*3` enumeration on macOS. Formatted descriptor patching log cleanly (`proto=0x%02x`).
  - [`firmware/app/src/dfu_service.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/firmware/app/src/dfu_service.c): Implemented 4-byte flash word boundary alignment with `0xFF` padding for DFU chunk writes, satisfying internal flash controller alignment.
  - [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/README.md): Synchronized protocol ID documentation with ADR-0013.
- **Physical Hardware Verification**:
  - Successfully programmed production firmware to PCA10059 dongle via J-Link probe `802007333`.
  - macOS instantiated both character device nodes: `/dev/cu.usbmodemF7820A1E3B161` (Console) and `/dev/cu.usbmodemF7820A1E3B163` (HSM AT).
  - Validated with `hsmutil --port /dev/cu.usbmodemF7820A1E3B163 firmware info` and DFU streaming upgrade.

---

## 2. Merged Feature Release: Yocto 6.1 (Blacksail) Upgrade & Password Policy (v0.5.0-alpha)

> [!NOTE]
> **Status**: Phase 6 (Merge & Release) Complete. Feature branch `task/upgrade-yocto-6.1-blacksail` was fast-forward merged into `main` at head commit [`aee860a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) (`aee860a39385cb71554f2243e94621a843d411b4`). Cumulative diff across 7 commits: **42 files changed, 767 insertions(+), 83 deletions(-)**. Post-merge quality audit and automated test suites achieved **100% compliance** across all verification gates.  
> Detailed feature note: [[features/yocto-boot-visibility-and-password-policy|Yocto Boot Visibility & Password Policy]].  
> Implementation Plans: [[Plan/Yocto Dev-Prod Boot Visibility, U-Boot Hardening, and Password Policy Implementation Plan|Implementation Plan: Yocto Dev-Prod Boot Visibility, U-Boot Hardening, and Password Policy]], [[Plan/Yocto 6.1 Blacksail Upgrade Implementation Plan|Implementation Plan: Yocto 6.1 Blacksail Upgrade]].  
> Specifications: [[Specification/Yocto Dev-Prod Boot Visibility, U-Boot Hardening, and Password Policy|Specification: Yocto Dev-Prod Boot Visibility, U-Boot Hardening, and Password Policy]], [[Specification/Yocto 6.1 Blacksail Upgrade|Specification: Yocto 6.1 Blacksail Upgrade]].  
> Architecture Decision Records: [[Architecture/Decisions/ADR-0007 - Decompose Poky into openembedded-core meta-yocto and bitbake|ADR-0007]], [[Architecture/Decisions/ADR-0008 - Internalize RPi RAUC Integration into meta-hsm-os|ADR-0008]], [[Architecture/Decisions/ADR-0009 - Kernel Driver llseek Version Guard and UNPACKDIR Migration|ADR-0009]], [[Architecture/Decisions/ADR-0010 - Kernel Boot Console Multiplexing and Command Line Specialization|ADR-0010]], [[Architecture/Decisions/ADR-0011 - Silent Non-Interactive U-Boot Bootloader Hardening|ADR-0011]], [[Architecture/Decisions/ADR-0012 - PAM pwquality Password Complexity and Expiration Policy|ADR-0012]].  
> Release Changelog: [[Changelog#v050-alpha-2026-11-05-yocto-61-blacksail-upgrade-boot-visibility-u-boot-hardening-password-policy|Workspace Release Changelog v0.5.0-alpha]].

### 2.0 Post-Merge Quality Audit & Verification Summary

| Verification Gate | Target Subsystem | Command / Evidence | Result | Audit Status |
| :--- | :--- | :--- | :--- | :--- |
| **Acceptance Criteria (AC-1..6)** | Air-Gapped OS (`rpi-z2w-yocto-hsm`) | Formal specification verification | All 6 acceptance criteria verified and satisfied | **100% Passed** |
| **Password Validator Test Suite** | Air-Gapped OS (`rpi-z2w-yocto-hsm`) | `./scripts/test-password-validator.sh` | **14/14 tests passed** (4 valid passwords accepted, 10 invalid properly rejected with rule violation messages) | **100% Passed** |
| **Security Configuration Verifier** | Air-Gapped OS (`rpi-z2w-yocto-hsm`) | `./scripts/verify-security-configs.sh` | **19/19 checks passed** (0 errors across YAML kas configs, bbappends, Kconfigs, PAM rules, and shadow settings) | **100% Passed** |
| **BitBake Recipe Syntax Check** | Kas Container (`rpi-z2w-yocto-hsm`) | BitBake recipe parser | **0 parse errors** across all recipes and layer configurations | **100% Passed** |
| **Kernel Driver Compatibility** | Kernel Module (`nrf52840-hsm-kmod`) | `.llseek = noop_llseek` version guard | Linux 6.12+ ABI compatibility verified | **100% Passed** |
| **Boot Visibility & Console Multiplexing** | U-Boot / Kernel Command Line | `rpi-cmdline.bbappend` & `silent-boot.cfg` | Dev dual-console broadcast (HDMI + UART) vs Prod silent non-interactive boot verified | **100% Passed** |

### 2.1 Multi-Repository Git Topology

```mermaid
gitGraph
    commit id: "v0.4.0-alpha"
    commit id: "f4adf0b (img output)"
    branch "task/upgrade-yocto-6.1-blacksail" order: 1
    checkout "task/upgrade-yocto-6.1-blacksail"
    commit id: "515ff0c (layers)"
    commit id: "d15e5c5 (rauc)"
    commit id: "fc8259a (unpackdir)"
    commit id: "7d52c9b (llseek)"
    commit id: "3634d7a (docs)"
    commit id: "5155f4c (pwquality)"
    commit id: "aee860a (verify)"
    checkout main
    merge "task/upgrade-yocto-6.1-blacksail" id: "aee860a (fast-forward)"
    commit id: "v0.5.0-alpha"
```

### 2.2 Subsystem Development Commits & File Inventory

- **Repository**: [`rpi-z2w-yocto-hsm/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm)
- **Active Branch**: `main` (Fast-forward merged from `task/upgrade-yocto-6.1-blacksail`)
- **Head Commit**: [`aee860a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) (`aee860a39385cb71554f2243e94621a843d411b4`)
- **Cumulative Diff**: 42 files changed, 767 insertions(+), 83 deletions(-)
- **Delivered Commits**:
  - [`aee860a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *docs: synchronize README directory layout, verification suites, and ADR cross-references*
  - [`5155f4c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *feat(yocto): implement boot visibility, u-boot hardening, and hsmutil password security policy*
  - [`3634d7a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *docs: update for Yocto 6.1 blacksail*
  - [`7d52c9b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *nrf52840-hsm-kmod: Linux 6.12 llseek compatibility*
  - [`fc8259a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *meta-hsm-os: migrate to UNPACKDIR, drop debug-tweaks*
  - [`d15e5c5`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *meta-hsm-os: internalize RPi RAUC A/B integration, layer compat blacksail*
  - [`515ff0c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) — *build: move kas layers to Yocto 6.1 blacksail (openembedded-core/bitbake/meta-yocto)*
- **Key Modified & Added Files**:
  - Declarative Layer Specs: [`kas-project.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/kas-project.yml), [`kas-dev.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/kas-dev.yml), [`kas-prod.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/kas-prod.yml), [`meta-hsm-os/conf/layer.conf`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/conf/layer.conf).
  - Boot Visibility & Console Multiplexing: [`meta-hsm-os/recipes-bsp/bootfiles/rpi-cmdline.bbappend`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-bsp/bootfiles/rpi-cmdline.bbappend).
  - Hardened Non-Interactive U-Boot: [`meta-hsm-os/recipes-bsp/u-boot/files/silent-boot.cfg`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-bsp/u-boot/files/silent-boot.cfg), [`meta-hsm-os/recipes-bsp/u-boot/files/squashfs.cfg`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-bsp/u-boot/files/squashfs.cfg), [`meta-hsm-os/recipes-bsp/u-boot/u-boot_%.bbappend`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-bsp/u-boot/u-boot_%.bbappend), [`meta-hsm-os/recipes-bsp/rpi-u-boot-scr/files/boot.cmd.in`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-bsp/rpi-u-boot-scr/files/boot.cmd.in), [`meta-hsm-os/recipes-bsp/rpi-u-boot-scr/rpi-u-boot-scr.bbappend`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-bsp/rpi-u-boot-scr/rpi-u-boot-scr.bbappend).
  - Operator Identity & Password Policy: [`meta-hsm-os/recipes-core/users/hsmutil-user.bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-core/users/hsmutil-user.bb), [`meta-hsm-os/recipes-core/init-wizard/files/first-login-wizard.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-core/init-wizard/files/first-login-wizard.sh), [`meta-hsm-os/recipes-extended/libpwquality/libpwquality_%.bbappend`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-extended/libpwquality/libpwquality_%.bbappend), [`meta-hsm-os/recipes-extended/libpwquality/files/pwquality.conf`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-extended/libpwquality/files/pwquality.conf), [`meta-hsm-os/recipes-extended/shadow/shadow_%.bbappend`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-extended/shadow/shadow_%.bbappend), [`meta-hsm-os/recipes-extended/shadow/shadow-sysroot_%.bbappend`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-extended/shadow/shadow-sysroot_%.bbappend).
  - Out-of-Tree Driver: [`meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c), [`meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/nrf52840-hsm-kmod.bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/nrf52840-hsm-kmod.bb).
  - Internalized RAUC Integration: [`meta-hsm-os/classes/rauc-integration.bbclass`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/classes/rauc-integration.bbclass), [`meta-hsm-os/recipes-core/udev/files/raspberrypi-rauc.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-core/udev/files/raspberrypi-rauc.rules), [`meta-hsm-os/recipes-kernel/linux/files/rauc.cfg`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-kernel/linux/files/rauc.cfg).
  - Automated Test Suites: [`scripts/test-password-validator.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/scripts/test-password-validator.sh), [`scripts/verify-security-configs.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/scripts/verify-security-configs.sh).
  - Root Documentation: [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/README.md), [`Makefile`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/Makefile).

---

## 3. Merged Feature Release: Reset Confirmation & Multi-Device Disambiguation (v0.3.0)

> [!NOTE]
> **Status**: Phase 6 (Merge & Release) Complete. Feature branches were fast-forward merged into base branches (`master` / `main`) and pruned. Comprehensive Quality Audit and post-merge regression test suites achieved **100% compliance** across all repositories.  
> Detailed feature note: [[features/hsmutil-reset-and-multi-device-disambiguation|Reset Confirmation & Multi-Device Disambiguation]].  
> Implementation Plan: [[Plan/Reset Confirmation and Multi-Device Disambiguation Implementation Plan|Reset Confirmation & Multi-Device Disambiguation Implementation Plan]].  
> Specification: [[Specification/Reset Confirmation and Multi-Device Disambiguation|Reset Confirmation & Multi-Device Disambiguation Specification]].  
> Architecture Decision Record: [[Architecture/Decisions/ADR-0004 - Factory Reset Semantics and Safeguards|ADR-0004: Factory Reset Semantics and Safeguards]].  
> Release Changelog: [[Changelog|Release v0.3.0 - Factory Reset Safeguards & Multi-Device Auto-Discovery Disambiguation]].

### 2.0 Post-Merge Quality Audit & Verification Summary

| Verification Gate | Target Subsystem | Command | Result | Audit Status |
| :--- | :--- | :--- | :--- | :--- |
| **Code Cleanliness & Style** | CLI, Firmware, Scripts | Static analysis & linter checks | Zero dead code, proper error wrapping, explicit comments preserved | **100% Passed** |
| **Firmware Unit Tests** | `nrf52840-hsm-firmware` | `ctest --test-dir firmware/lib/build --output-on-failure` | 100% pass across crypto, keystore, and AT protocol engine | **100% Passed** |
| **Firmware Sysbuild** | `nrf52840-hsm-firmware` | `west build -b nrf52840dongle/nrf52840 firmware/app -d firmware/app/build-prod` | Dual-stage bootloader + MCUboot application built cleanly | **100% Passed** |
| **CLI Unit Tests** | `nrf52840-hsm-cli` | `go test ./... -v` | 100% pass across discovery, domain errors, and reset command UI tests | **100% Passed** |
| **CLI Cross-Compilation** | `nrf52840-hsm-cli` | `make cli-build-all` | Clean builds for `darwin/arm64`, `linux/arm64`, `linux/amd64`, `windows/arm64`, `windows/amd64` | **100% Passed** |
| **Mock PTY Integration** | Workspace Root | `make integration-test` | End-to-end integration tests including factory reset zeroization and safeguards | **100% Passed** |

### 2.1 Multi-Repository Git Topology

```mermaid
gitGraph
    commit id: "v0.2.0"
    branch "feature/factory-reset-zeroization" order: 1
    checkout "feature/factory-reset-zeroization"
    commit id: "166c307 (Firmware: reset & AT)"
    commit id: "ae087c1 (Firmware: README)"
    checkout main
    branch "feature/reset-safeguard-and-disambiguation" order: 2
    checkout "feature/reset-safeguard-and-disambiguation"
    commit id: "29659c2 (CLI: -y flag & prompt)"
    commit id: "c110845 (CLI: README)"
    checkout main
    branch "feature/reset-and-disambiguation-tests" order: 3
    checkout "feature/reset-and-disambiguation-tests"
    commit id: "c4fb7d6 (Root: Mock PTY & test)"
    commit id: "61a400e (Root: README)"
    checkout main
    merge "feature/factory-reset-zeroization" id: "ae087c1 (Firmware main)"
    merge "feature/reset-safeguard-and-disambiguation" id: "c110845 (CLI main)"
    merge "feature/reset-and-disambiguation-tests" id: "61a400e (Root master)"
    commit id: "v0.3.0 (Release)"
```

### 2.2 Subsystem Development Commits & File Inventory

#### 1. Firmware Subsystem (`nrf52840-hsm-firmware`)
- **Active Branch**: `main` (Fast-forward merged from `feature/factory-reset-zeroization`; feature branch deleted)
- **Latest Commit**: [`ae087c1`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) — *docs(firmware): update README with CC310 factory reset and AT+RESET*
- **Base Feature Commit**: [`166c307`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) — *feat(keystore): implement keystore_factory_reset with CC310 zeroization and AT+FACTORYRESET*
- **Modified Files**:
  - [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/README.md): Documented hardware zeroization and AT+RESET/AT+FACTORYRESET commands.
  - [`firmware/lib/include/hsm/keystore.h`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/firmware/lib/include/hsm/keystore.h) (+10 lines): Added `int keystore_factory_reset(void);` API prototype.
  - [`firmware/lib/src/keystore.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/firmware/lib/src/keystore.c) (+21 lines): Implemented hardware zeroization looping slots 1..32, CC310 key destruction, `sss_zeroize()`, default PIN restoration, and NVS persistence.
  - [`firmware/lib/src/at_commands.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/firmware/lib/src/at_commands.c) (+7 lines): Bound `AT+RESET` and alias `AT+FACTORYRESET` to `keystore_factory_reset()`.
- **Test Verification**:
  - `ctest` passed 100%.
  - Sysbuild production build passed cleanly.

#### 2. Host CLI Subsystem (`nrf52840-hsm-cli`)
- **Active Branch**: `main` (Fast-forward merged from `feature/reset-safeguard-and-disambiguation`; feature branch deleted)
- **Latest Commit**: [`c110845`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli) — *docs(cli): update README with reset safeguards and multi-dongle disambiguation*
- **Base Feature Commit**: [`29659c2`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli) — *feat(cli): add reset confirmation safeguard and multi-device auto-discovery disambiguation*
- **Modified Files**:
  - [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli/README.md): Documented reset safeguards, `-y` flag, and multi-dongle auto-discovery disambiguation.
  - [`internal/domain/at_errors.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli/internal/domain/at_errors.go) (+18 lines): Added `ErrMultipleDevicesDetected` error type formatting multi-device instructions.
  - [`internal/infra/serial/discovery.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli/internal/infra/serial/discovery.go) (+79 lines): Refactored `AutoDiscoverPortTargeting()` to reject multi-dongle ambiguity; implemented `ResolvePortOrSerial()`.
  - [`internal/infra/serial/discovery_test.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli/internal/infra/serial/discovery_test.go) (+239 lines): Added unit test suite covering discovery edge cases.
  - [`internal/ui/cli/auth.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli/internal/ui/cli/auth.go) (+30 lines): Added `-y, --yes` flag handling, interactive stdin prompt, cancellation logic, and success feedback.
  - [`internal/ui/cli/cli_test.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli/internal/ui/cli/cli_test.go) (+97 lines): Added CLI test cases for `reset` command confirmation and bypass.
  - [`internal/ui/cli/migrate.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli/internal/ui/cli/migrate.go) (+20 lines): Updated migration targeting via `ResolvePortOrSerial()`.
  - [`internal/ui/cli/root.go`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli/internal/ui/cli/root.go) (+10 lines): Bound `--yes` flag and enhanced error formatting.
- **Test Verification**:
  - `go test ./... -v` passed 100% across all packages.
  - Cross-compilation verified cleanly for darwin/arm64, linux/arm64, linux/amd64, windows/arm64, windows/amd64.

#### 3. Workspace Root & Test Harness (`nrf52840-hsm`)
- **Active Branch**: `master` (Fast-forward merged from `feature/reset-and-disambiguation-tests`; feature branch deleted)
- **Latest Commit**: [`61a400e`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) — *docs(root): update README with reset safeguards and multi-device disambiguation*
- **Base Feature Commit**: [`c4fb7d6`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) — *feat(scripts): add factory reset zeroization and confirmation test harness*
- **Modified Files**:
  - [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/README.md): Documented factory reset zeroization safeguards and multi-device targeting disambiguation.
  - [`scripts/mock_hsm_pty.py`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/scripts/mock_hsm_pty.py) (+25 lines): Added `AT+RESET` slot zeroization and master secret erasure.
  - [`scripts/test_at_client.py`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/scripts/test_at_client.py) (+84 lines): Added cryptographic reset assertion tests.
  - [`scripts/run_integration_tests.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/scripts/run_integration_tests.sh) (+20 lines): Added integration assertions for reset prompt cancellation and `--yes` flag.
- **Test Verification**:
  - `make integration-test` passed 100%.

---

## 3. Previous Feature Release History: USB Descriptors & Device Identification (v0.2.0)

> [!NOTE]
> **Status**: Feature branch `feature/usb-descriptors-ble-address` successfully merged into `main` / `master` across all component repositories.  
> Detailed feature note: [[features/usb-descriptors-ble-address|USB Descriptors & Device Identification]].  
> System release note: [[Changelog|Release v0.2.0 - USB Descriptors & Device Identification]].

### 2.1 Multi-Repository Git Topology

```mermaid
gitGraph
    commit id: "Genesis"
    branch "feature/usb-descriptors-ble-address" order: 1
    checkout "feature/usb-descriptors-ble-address"
    commit id: "53f764b (Firmware: BLE Serial & Proto Descriptors)"
    commit id: "201764b (CLI: Autodiscovery & Devices Command)"
    commit id: "65b1dd0 (PKCS#11: Suffix 3 Scoring & Serial Targeting)"
    checkout main
    merge "feature/usb-descriptors-ble-address" id: "adb9c1e (Firmware main)"
    merge "feature/usb-descriptors-ble-address" id: "c9f4590 (CLI main)"
    merge "feature/usb-descriptors-ble-address" id: "4673116 (PKCS#11 main)"
    commit id: "c29b40a (Vault master)"
    commit id: "4b6d55b (Workspace root)"
```

### 2.2 Subsystem Merged Commit Details

#### 1. Firmware (`nrf52840-hsm-firmware`)
- **Active Branch**: `main` (Merged `feature/usb-descriptors-ble-address`)
- **Merge Commit**: [`adb9c1e`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) — *docs(firmware): update README with USB descriptors and BLE address details*
- **Feature Commit**: [`53f764b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) — *feat(usb): implement dynamic serial from BLE address and configure interface descriptors*
- **Delivered Capabilities**:
  - Dynamic extraction of 48-bit factory BLE address from `NRF_FICR->DEVICEADDR[1]` (with BLE Random Static bitmask `0xC000`) and `NRF_FICR->DEVICEADDR[0]`.
  - Formatted 12-character uppercase hex serial (`%04X%08X`) registered via strong override of `usb_update_sn_string_descriptor()`.
  - User string descriptors (`USBD_STRING_DESCR_USER_DEFINE(primary)`): `"Zephyr CDC ACM Console"` and `"nRF52840 HSM AT Interface"`.
  - Dynamic protocol patching via `usb_serial_patch_descriptors()`: assigns Protocol `0x0001` (Console) on Interface 0 and `0x0002` (HSM AT API) on Interface 2 prior to calling `usb_enable(NULL)`.
  - Configured `CONFIG_USB_DEVICE_SN="000000000000"` and `CONFIG_HWINFO=y` in `prj.conf`.
- **Signed Binary Artifacts**:
  - `firmware/app/build-prod/app/zephyr/zephyr.signed.bin`
  - `firmware/app/build-prod/merged.hex`
  - `firmware/app/build-prod/dfu_application.zip`

#### 2. CLI (`nrf52840-hsm-cli`)
- **Active Branch**: `main` (Merged `feature/usb-descriptors-ble-address`)
- **Merge Commit**: [`c9f4590`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli) — *docs(cli): update README with serial port autodiscovery heuristics and serial targeting*
- **Feature Commit**: [`201764b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli) — *feat(cli): implement serial port autodiscovery heuristics and serial targeting*
- **Delivered Capabilities**:
  - Port candidate scoring: assigns macOS suffix `3` (AT data channel) score `+100` and demotes suffix `1` (Console logging) by `-50`.
  - Added `hsmutil devices` (alias `hsmutil list`) with optional `--json` output to enumerate connected dongles, displaying BLE serial, Console port, and AT data port.
  - Added persistent `--serial` (`-s`) flag across commands to target specific dongles by 12-digit hex BLE address or device UID.
  - Supported `NRF52840_HSM_SERIAL` environment variable.
  - Cross-compiled binaries for 5 host platforms: `darwin-arm64`, `linux-amd64`, `linux-arm64`, `windows-amd64.exe`, `windows-arm64.exe`.

#### 3. PKCS#11 Library (`nrf52840-hsm-libpkcs11`)
- **Active Branch**: `main` (Merged `feature/usb-descriptors-ble-address`)
- **Merge Commit**: [`4673116`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-libpkcs11) — *docs(p11): update README with AT port prioritization and serial targeting*
- **Feature Commit**: [`65b1dd0`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-libpkcs11) — *feat(p11): prioritize suffix '3' AT port and support NRF52840_HSM_SERIAL targeting*
- **Delivered Capabilities**:
  - Candidate port scoring (`serial_score_candidate`): rates macOS `tty.usbmodem*` suffix `3` at `1000`, `cu.usbmodem*` suffix `3` at `900`, demoting suffix `1` to `200`/`100`.
  - Quicksort candidate ordering (`qsort` with `compare_port_candidates`) to probe AT channels first.
  - Direct hardware targeting via `NRF52840_HSM_SERIAL` environment variable.
  - 100% CTest passage on `test_p11_mock` and physical hardware compatibility.

#### 4. Obsidian Vault (`nrf52840-hsm-obsidian`)
- **Active Branch**: `master`
- **Latest Commit**: [`1f347e8`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-obsidian) — *docs(vault): update git status, branch tracking, and release changelog for v0.2.0 post-merge*
- **Delivered Records**:
  - Feature note [[features/usb-descriptors-ble-address|USB Descriptors & Device Identification]].
  - System Specification [[Specification/USB Descriptors and Device Identification|USB Descriptors and Device Identification]].
  - Implementation Plan [[Plan/USB Descriptors and BLE Identification Implementation Plan|Implementation Plan: USB Descriptors & BLE Device Identification]].
  - ADRs: [[Architecture/Decisions/ADR-0001 - Hardware BLE Address for Deterministic USB Serial Number|ADR-0001]], [[Architecture/Decisions/ADR-0002 - In-Tree Protocol Descriptor Patching vs macOS DriverKit Extension|ADR-0002]], [[Architecture/Decisions/ADR-0003 - Host Port Discovery and Serial Targeting Strategy|ADR-0003]].
  - Session archival [[Sessions/9f9ae0e3-f181-44f3-8dde-7b25c55cf4e3|Phase 3-5 Lifecycle Session]].
  - Release Changelog [[Changelog|Workspace Release Changelog]].

#### 5. Workspace Root Orchestrator (`nrf52840-hsm`)
- **Active Branch**: `master` / `main`
- **Latest Commit**: [`4b6d55b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) — *docs(root): update workspace README with USB descriptors and BLE device targeting*
- **Delivered Updates**:
  - Updated root [README.md](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/README.md) with deterministic macOS TTY device node mapping, USB interface table, and multi-device targeting commands.

---

## 4. Physical Hardware Topologies & Validation

Connected hardware dongles detected and verified via `hsmutil devices`:

```text
[1] Serial / BLE:  FD54E793A75540C9
    AT Data Port:  /dev/tty.usbmodem31424103
    Console Port:  /dev/tty.usbmodem31424101
    USB ID:        1209:0001 (nRF52840 HSM Dongle)

[2] Serial / BLE:  3302311888499AC7
    AT Data Port:  /dev/tty.usbmodem31424403
    Console Port:  /dev/tty.usbmodem31424401
    USB ID:        1209:0001 (nRF52840 HSM Dongle)
```

### 4.1 Validation Matrix (100% Passed)
- **USB Descriptors**: Validated on physical PCA10059 dongles with dynamic 12-digit hex BLE serial numbers (`%04X%08X`).
- **Protocol Identifiers**: Dynamic runtime descriptor patching sets Protocol `0x0001` (Console) on Interface 0 and `0x0002` (HSM AT API) on Interface 2.
- **macOS TTY Mapping**: Suffix `1` attached to Zephyr console logging; Suffix `3` attached to HSM AT data stream.
- **Dual-Device Concurrency & Serial Targeting**: Concurrently tested two connected hardware dongles with `hsmutil devices` and `hsmutil info -s <SERIAL>`, confirming complete isolation without port crosstalk.

---

## 5. Architecture Decision Records (ADRs)

- [[Architecture/Decisions/ADR-0001 - Hardware BLE Address for Deterministic USB Serial Number|ADR-0001: Hardware BLE Address for Deterministic USB Serial Number]]
- [[Architecture/Decisions/ADR-0002 - In-Tree Protocol Descriptor Patching vs macOS DriverKit Extension|ADR-0002: In-Tree Protocol Descriptor Patching vs macOS DriverKit Extension]]
- [[Architecture/Decisions/ADR-0003 - Host Port Discovery and Serial Targeting Strategy|ADR-0003: Host Port Discovery and Serial Targeting Strategy]]
- [[Architecture/Decisions/ADR-0004 - Factory Reset Semantics and Safeguards|ADR-0004: Factory Reset Semantics and Safe Erasure Safeguards]]
- [[Architecture/Decisions/ADR-0005 - Custom BitBake img Image Type via WIC Rename|ADR-0005: Custom BitBake img Image Type via WIC Rename]]
- [[Architecture/Decisions/ADR-0006 - AT-Protocol DFU Chunk Streaming and Deferred MCUboot Swap|ADR-0006: AT-Protocol DFU Chunk Streaming & Deferred MCUboot Swap Architecture]]
- [[Architecture/Decisions/ADR-0007 - Decompose Poky into openembedded-core meta-yocto and bitbake|ADR-0007: Decompose Poky into openembedded-core, meta-yocto and bitbake]]
- [[Architecture/Decisions/ADR-0008 - Internalize RPi RAUC Integration into meta-hsm-os|ADR-0008: Internalize RPi RAUC Integration into meta-hsm-os]]
- [[Architecture/Decisions/ADR-0009 - Kernel Driver llseek Version Guard and UNPACKDIR Migration|ADR-0009: Kernel Driver llseek Guard & UNPACKDIR Migration]]
- [[Architecture/Decisions/ADR-0010 - Kernel Boot Console Multiplexing and Command Line Specialization|ADR-0010: Kernel Boot Console Multiplexing & Command Line Specialization]]
- [[Architecture/Decisions/ADR-0011 - Silent Non-Interactive U-Boot Bootloader Hardening|ADR-0011: Silent Non-Interactive U-Boot Bootloader Hardening]]
- [[Architecture/Decisions/ADR-0012 - PAM pwquality Password Complexity and Expiration Policy|ADR-0012: PAM pwquality Password Complexity & Expiration Policy]]
- [[Architecture/Decisions/ADR-0013 - Standard CDC-ACM AT Protocol Descriptors for macOS Dual Enumeration|ADR-0013: Standard CDC-ACM AT Protocol Descriptors for macOS Dual Enumeration]]

---

## 6. Upcoming & In-Flight Features

- **[[features/subrepo-rename-hsm-pkcs11|Sub-Repository Renaming to hsm-pkcs11 with libgphsm ABI Invariance]]**:
  - **Status**: **Phase 6 Post-Merge Complete (Merged into main via PR #1)**.
  - **Pull Request**: [#1 (https://github.com/gpfister/hsm/pull/1)](https://github.com/gpfister/hsm/pull/1)
  - **Merged Root Commit**: [`81d2cb9`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`81d2cb9`) — *chore(workspace): standardize PKCS#11 sub-repo to hsm-pkcs11 (#1)*
  - **Branch Cleanup**: `task/rename-subrepo-hsm-pkcs11` deleted locally and remotely. Local `main` fast-forwarded and up to date with `origin/main`.
  - **Sub-Repo Path**: [`hsm-pkcs11/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-pkcs11) (moved from `libgphsm/`).
  - **GitHub Remote**: `gpfister/hsm-pkcs11` (renamed from `gpfister/hsm-libpkcs11`).
  - **Formal Spec**: [[Specification/Sub-Repository Renaming to hsm-pkcs11|Sub-Repository Renaming to hsm-pkcs11 Specification]]
  - **Implementation Plan**: [[Plan/Sub-Repository Renaming to hsm-pkcs11 Implementation Plan|Sub-Repository Renaming to hsm-pkcs11 Implementation Plan]]
  - **Architecture Decision Record**: [[Architecture/Decisions/ADR-0018 - Sub-Repository Renaming to hsm-pkcs11 with libgphsm ABI Invariance|ADR-0018: Sub-Repository Renaming to hsm-pkcs11 with libgphsm ABI Invariance]]
  - **Verification Status**: 100% passing across `make status`, `make libpkcs11-build`, `make libpkcs11-test`, and `make integration-test`. Working trees clean on `main`.

- **[[features/fix-macos-cdc-acm-enumeration|Fix macOS CDC-ACM Enumeration for Interface 2 (HSM AT Channel)]]**:
  - **Status**: **Merged into `feature/at-dfu-support` (Phase 6 Post-Merge Complete)**.
  - **Merge Type**: Fast-forward merge (`7aa1d2b..1d76b0d`) into `feature/at-dfu-support`.
  - **Active Branch**: `feature/at-dfu-support` (working tree clean, HEAD: [`1d76b0d`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware)).
  - **Formal Spec**: [[Specification/Fix macOS CDC-ACM Enumeration for Interface 2|Fix macOS CDC-ACM Enumeration for Interface 2 Specification]]
  - **Implementation Plan**: [[Plan/Fix macOS CDC-ACM Enumeration for Interface 2 Implementation Plan|Fix macOS CDC-ACM Enumeration for Interface 2 Implementation Plan]]
  - **Architecture Decision Record**: [[Architecture/Decisions/ADR-0013 - Standard CDC-ACM AT Protocol Descriptors for macOS Dual Enumeration|ADR-0013: Standard CDC-ACM AT Protocol Descriptors for macOS Dual Enumeration]]
  - **Merged Commits (`bugfix/macos-cdc-acm-enumeration` $\rightarrow$ `feature/at-dfu-support`)**:
    - [`1d76b0d`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) — *docs(firmware): update README with CDC-ACM AT protocol descriptor standardization (ADR-0013)*
    - [`0e7361b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) — *fix(usb): standard CDC-ACM AT protocol descriptors for macOS dual enumeration (ADR-0013)*
  - **Modified Files**:
    - [`firmware/app/src/usb_serial.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/firmware/app/src/usb_serial.c): Standardized Interface 2 descriptor and IAD to Protocol `0x01` (ITU-T V.250).
    - [`firmware/app/src/dfu_service.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/firmware/app/src/dfu_service.c): Added 4-byte flash word boundary alignment with `0xFF` padding for DFU chunk writes.
    - [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/README.md): Updated protocol documentation.
  - **Hardware Verification**:
    - Programmed via Segger J-Link probe `802007333` onto physical PCA10059 dongle (`F7:82:0A:1E:3B:16`).
    - Both device nodes enumerated cleanly on macOS: `/dev/cu.usbmodemF7820A1E3B161` (Console) and `/dev/cu.usbmodemF7820A1E3B163` (HSM AT).
    - Validated with `hsmutil --port /dev/cu.usbmodemF7820A1E3B163 firmware info` and DFU chunk stream. 100% Passed.

- **[[features/at-protocol-dfu-support|AT-Protocol DFU Support (`AT+DFU_INFO?`, `AT+DFU_CHUNK`, `AT+DFU_APPLY`)]]**:
  - **Status**: Implemented & Hardware Verified (Phase 5 Pre-Merge Review Complete — Ready for Base Branch Merge).
  - **Formal Spec**: [[Specification/AT-Protocol DFU Support|AT-Protocol DFU Support Specification]]
  - **Implementation Plan**: [[Plan/AT-Protocol DFU Support Implementation Plan|AT-Protocol DFU Support Implementation Plan]]
  - **Architecture Decision Record**: [[Architecture/Decisions/ADR-0006 - AT-Protocol DFU Chunk Streaming and Deferred MCUboot Swap|ADR-0006: AT-Protocol DFU Chunk Streaming & Deferred MCUboot Swap Architecture]]
  - **Feature Branch Commits (`feature/at-dfu-support`)**:
    - Firmware: [`1d76b0d`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) (HEAD of `feature/at-dfu-support`, includes `7aa1d2b`, `0e7361b`, `1d76b0d`)
    - CLI: [`7613d43`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) — *feat(dfu): add AT-protocol DFU support (DFUInfo, DFUChunk, DFUApply)*
    - Root: [`2a2a9ce`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) — *feat(scripts): add AT DFU simulation and end-to-end integration tests*
  - **Verification Status**: 100% passing across firmware build, CLI unit tests (`go test ./...`), and root end-to-end integration test harness (`make integration-test`).

- **[[features/hsmutil-reset-and-multi-device-disambiguation|Reset Confirmation & Multi-Device Disambiguation]]**:
  - **Status**: Completed & Released (v0.3.0) — Phase 6 Post-Merge Complete.
  - **Formal Spec**: [[Specification/Reset Confirmation and Multi-Device Disambiguation|Reset Confirmation and Multi-Device Disambiguation Specification]]
  - **Implementation Plan**: [[Plan/Reset Confirmation and Multi-Device Disambiguation Implementation Plan|Reset Confirmation & Multi-Device Disambiguation Implementation Plan]]
  - **Specification Session**: [[Sessions/36b74c4b-dd01-44e1-9405-48fdc8d21d87|Session 36b74c4b]]
  - **Planning Session**: [[Sessions/4b1bb45a-82b0-4966-bacf-254b577ad6f2|Session 4b1bb45a]]
  - **Merged Base Commits**:
    - Root: `master` at [`61a400e`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm)
    - Firmware: `main` at [`ae087c1`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware)
    - CLI: `main` at [`c110845`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli)
  - **Verification Status**: 100% passing across firmware `ctest`, sysbuild, CLI unit tests, cross-compilation, and root integration test harness. Working trees clean across all repositories.

---

## 7. Related Documentation

- [[00 - Index|Vault Index]]
- [[Changelog|Workspace Release Changelog]]
- [[features/fix-tty-hsm-naming-and-devices-output|Feature Specification: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]
- [[features/fix-tty-hsm-permissions-raw-serial|Feature Specification: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]
- [[features/subrepo-rename-hsm-pkcs11|Sub-Repository Renaming to hsm-pkcs11 Feature Specification]]
- [[Specification/Sub-Repository Renaming to hsm-pkcs11|Sub-Repository Renaming to hsm-pkcs11 Specification]]
- [[Plan/Sub-Repository Renaming to hsm-pkcs11 Implementation Plan|Sub-Repository Renaming to hsm-pkcs11 Implementation Plan]]
- [[Architecture/Decisions/ADR-0018 - Sub-Repository Renaming to hsm-pkcs11 with libgphsm ABI Invariance|ADR-0018: Sub-Repository Renaming to hsm-pkcs11 with libgphsm ABI Invariance]]
- [[features/documentation-terminology-generalization|Documentation Terminology Generalization Feature Specification]]
- [[features/fix-macos-cdc-acm-enumeration|Fix macOS CDC-ACM Enumeration for Interface 2 Feature Specification]]
- [[features/yocto-boot-visibility-and-password-policy|Yocto Boot Visibility & Password Policy Feature Specification]]
- [[features/uncompressed-img-disk-image-output|Uncompressed Disk Image .img Output Feature Specification]]
- [[features/usb-descriptors-ble-address|USB Descriptors & Device Identification Feature Specification & Implementation]]
- [[features/hsmutil-reset-and-multi-device-disambiguation|Reset Confirmation & Multi-Device Disambiguation Feature Specification]]
- [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]]
- [[Development/Yocto Build and RAUC Update Guide|Yocto Build & RAUC Update Guide]]
- [[Architecture/USB Composite Stack|USB Composite Stack Architecture]]
- [[Development/CLI Reference|hsmutil CLI Reference]]
