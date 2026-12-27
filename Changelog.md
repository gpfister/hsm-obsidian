---
title: Workspace Release Changelog
tags:
  - release
  - changelog
  - history
  - milestones
created: 2026-10-31
updated: 2026-12-27
---

# Workspace Release Changelog

This document tracks all formal releases, milestone deliveries, and post-merge changelog notes across the orchestrated multi-repository workspace (`ncs-nrf52840dongle-kms`).

---

## [Merged] — 2026-12-27: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output (Merged into main via Yocto PR #3 & CLI PR #6)

> [!NOTE]
> **Post-Merge Milestone**: Standardization of Linux HSM device node naming, elimination of duplicate device entries in `gphsm devices`, and `BuildMode`-conditioned `gphsm devices` output across the air-gapped Raspberry Pi HSM appliance ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and host CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli)) successfully merged into `main`. Replaces inverted numeric `0`/`1` `port_index` suffixes in `nrf52840-hsm-kmod` with role-based `/dev/tty.hsm<serial>` (AT channel) and `/dev/tty.hsm<serial>-debug` (Zephyr console, `hsm_dev_mode != 0` only), removes the redundant `/dev/tty.hsm` udev symlink, hardens `gphsm` serial discovery (`-debug` stripping/demotion, bare `tty.hsm` skip, `filepath.EvalSymlinks` deduplication), and introduces `BuildMode` (`prod` vs `debug`) wired from `HSM_DEV_MODE` in `gphsm.bb` and `make build-debug` in `hsm-cli`.
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merged Pull Requests & Commits**:
> - **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged PR [#3 (https://github.com/gpfister/hsm-yocto-rpi/pull/3)](https://github.com/gpfister/hsm-yocto-rpi/pull/3) from `bugfix/tty-hsm-naming-and-devices-output` into `main` (Worktree/branch cleaned up)
>   - Commit: [`0133833`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`01338337bcbd83145b6a3c0a74bf83d435309063`) — *fix(hsm-kmod,gphsm): use role-based /dev/tty.hsm* naming, drop tty.hsm symlink, wire HSM_DEV_MODE to BuildMode (#3)*
> - **Host Management CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: Merged PR [#6 (https://github.com/gpfister/hsm-cli/pull/6)](https://github.com/gpfister/hsm-cli/pull/6) from `bugfix/tty-hsm-naming-and-devices-output` into `main` (Worktree/branch cleaned up)
>   - Commit: [`09cb422`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`09cb4227f52a916bc0d02727b080626b704de735`) — *fix(serial,cli): harden tty.hsm* discovery and condition devices output on BuildMode (#6)*
> - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `docs/fix-tty-hsm-naming`
>   - Commits: [`f3b8909`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian), [`d515327`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian), and post-merge release commit.
> - **Branch Cleanup**: Feature branches and worktrees (`bugfix/tty-hsm-naming-and-devices-output` / `fix-tty-hsm-naming`) cleanly merged, deleted, and pruned in `hsm-yocto-offgrid-rpi` and `hsm-cli`.
>
> **Deliverable Scope & Changes**:
> 1. **Interface-Role Device Node Naming (`nrf52840_hsm.c`)**:
>    - Replaced inverted numeric `0`/`1` `port_index` suffixes with `/dev/tty.hsm<serial>` for the HSM AT channel (`iface_num >= 2`, all modes) and `/dev/tty.hsm<serial>-debug` for the Zephyr debug console (`iface_num < 2`, `hsm_dev_mode != 0` only).
> 2. **Removal of `/dev/tty.hsm` udev Symlink (`99-nrf52840-hsm.rules`)**:
>    - Removed `SYMLINK+="tty.hsm"` while preserving `GROUP="dialout", MODE="0660", TAG+="systemd"` for `KERNEL=="tty.hsm*"`.
> 3. **CLI Serial Discovery Hardening (`hsm-cli/internal/infra/serial/discovery.go`)**:
>    - Strips `-debug` case-insensitively in `ExtractBLEAddressFromPort()`, demotes `-debug` by `-100` in `PortPriority()`, skips bare `tty.hsm`, and deduplicates canonical paths via `filepath.EvalSymlinks()` in `scanHSMDevNodesFromGlob()`.
> 4. **Prod/Debug `BuildMode` & `gphsm devices` Output (`version.go`, `device.go`, `Makefile`, `gphsm.bb`)**:
>    - Introduced `BuildMode = "prod"` (wired from `HSM_DEV_MODE` in `gphsm.bb` and `make build-debug` in `hsm-cli`), emitting compact single-line output (`DataPort` + `Serial`) in production and verbose multi-line metadata in debug builds while keeping `gphsm devices --json` invariant.
> 5. **Architecture & Documentation Formalization**:
>    - Formalized [[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038: Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode]].
>    - Authored [[Specification/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output|Technical Specification]], [[Plan/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output Implementation Plan|Implementation Plan]], and [[features/fix-tty-hsm-naming-and-devices-output|Feature Specification]].
>    - Updated [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]], [[00 - Index|Vault Index]], [[git-status|Workspace Git Status]], and [[Changelog|Workspace Release Changelog]].
>
> **Associated Architecture & Decision Artifacts**:
> - [[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038: Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode]]
> - [[features/fix-tty-hsm-naming-and-devices-output|Feature Specification: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]
> - [[Specification/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output|Technical Specification: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod-Debug Output]]
> - [[Plan/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output Implementation Plan|Implementation Plan: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod-Debug Output]]
> - [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]]

---

## [Merged] — 2026-12-20: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility (Merged into main via Yocto PR #2 & CLI PR #5)

> [!NOTE]
> **Post-Merge Milestone**: Defense-in-depth resolution of `/dev/tty.hsm*` `Permission denied` (`EACCES`) and latent `ENOTTY` failures when the unprivileged `hsmutil` operator runs `gphsm` commands (`gphsm device status`, `gphsm device reset`) on the air-gapped Raspberry Pi HSM appliance ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and host CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli)) successfully merged into `main`. Enforces `0660` (`crw-rw----`) devtmpfs permissions in `nrf52840-hsm-kmod`, scopes `99-nrf52840-hsm.rules` to `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm"`, implements TTY `termios` `ioctl` and `.poll` support in `nrf52840_hsm.c`, and adds a bounded raw character-device fallback (`rawFilePort`) in `gphsm` on `ENOTTY` without masking `EACCES`.
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merged Pull Requests & Commits**:
> - **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged PR [#2 (https://github.com/gpfister/hsm-yocto-rpi/pull/2)](https://github.com/gpfister/hsm-yocto-rpi/pull/2) from `fix/tty-hsm-permissions-raw-serial` into `main` (Worktree/branch cleaned up)
>   - Commit: [`ba96a96`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`ba96a96df96eb04fede59ff7095e222a7301fa0c`) — *fix(nrf52840-hsm-kmod): set 0660 devnode mode, scope udev rules, add TTY ioctl/poll (#2)*
> - **Host Management CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: Merged PR [#5 (https://github.com/gpfister/hsm-cli/pull/5)](https://github.com/gpfister/hsm-cli/pull/5) from `fix/tty-hsm-permissions-raw-serial` into `main` (Worktree/branch cleaned up)
>   - Commit: [`efc8623`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`efc8623990a6703c544c92a8be4f7ce57fbe6641`) — *fix(serial): add raw character-device fallback for /dev/tty.hsm* on ENOTTY (#5)*
> - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `docs/fix-tty-hsm-permissions-raw-serial`
>   - Commits: [`13c7bdb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian), [`5b00805`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian), and post-merge release commit.
> - **Branch Cleanup**: Feature branches and worktrees (`fix/tty-hsm-permissions-raw-serial`) cleanly merged, deleted, and pruned in `hsm-yocto-offgrid-rpi` and `hsm-cli`.
>
> **Deliverable Scope & Changes**:
> 1. **Kernel Driver `.devnode` Permissions (`nrf52840_hsm.c`)**:
>    - Assigned `hsm_class->devnode = hsm_devnode;` (`*mode = 0660;` with Linux 6.2+ `const struct device *` guard) so `devtmpfs` creates `/dev/tty.hsm*` with `0660` (`crw-rw----`, never `0666`) even before `udev` rules execute.
> 2. **Scoped `udev` Rules (`99-nrf52840-hsm.rules`)**:
>    - Added explicit `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm"` scoping to both rules enforcing `GROUP="dialout"`, `MODE="0660"`, `TAG+="systemd"`, and `SYMLINK+="tty.hsm"`.
> 3. **Kernel Driver TTY `ioctl` & `.poll` Compatibility (`nrf52840_hsm.c`)**:
>    - Extended `struct hsm_port` with a `port->lock`-protected `struct ktermios termios`, `modem_status`, and `excl`.
>    - Implemented `.unlocked_ioctl` (`TCGETS`, `TCSETS*`, `TIOCMGET/SET/BIS/BIC`, `TIOCEXCL/NXCL`, `TCFLSH`, `TCSBRK`, `FIONREAD` with `copy_from_user`/`copy_to_user` `-EFAULT` checks) and `.poll` (`EPOLLIN | EPOLLRDNORM | EPOLLOUT | EPOLLWRNORM` when connected; `EPOLLERR | EPOLLHUP` on disconnect).
> 4. **Raw Character-Device Fallback (`hsm-cli`)**:
>    - Abstracted `SerialATTransport.port` behind an internal `serialPort` interface (`at_transport.go`), keeping `go.bug.st/serial` as primary for standard TTYs and mock PTYs.
>    - Surfaces `EACCES`/`os.ErrPermission` immediately without masking permission errors.
>    - Falls back to `rawFilePort` (`raw_port_unix.go`, `os.OpenFile(..., os.O_RDWR, 0)` with `SetReadDeadline` + `unix.Poll` fallback and `25ms` bounded `ResetInputBuffer()`) on `ENOTTY` / `InvalidSerialPort`, with Windows build-tagged stub (`raw_port_windows.go`) and unit tests (`raw_port_unix_test.go`).
> 5. **Architecture & Documentation Formalization**:
>    - Formalized [[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037: Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback]].
>    - Authored [[investigations/2026-12-19 - tty.hsm Permission Denied and Raw Character-Device ENOTTY|Issue Assessment]], [[Specification/Fix tty.hsm Permissions and Raw-Device TTY Compatibility|Technical Specification]], [[Plan/Fix tty.hsm Permissions and Raw-Device TTY Compatibility Implementation Plan|Implementation Plan]], and [[features/fix-tty-hsm-permissions-raw-serial|Feature Specification]].
>    - Updated [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]], [[00 - Index|Vault Index]], [[git-status|Workspace Git Status]], and [[Changelog|Workspace Release Changelog]].
>
> **Associated Architecture & Decision Artifacts**:
> - [[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037: Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback]]
> - [[features/fix-tty-hsm-permissions-raw-serial|Feature Specification: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]
> - [[Specification/Fix tty.hsm Permissions and Raw-Device TTY Compatibility|Technical Specification: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]
> - [[Plan/Fix tty.hsm Permissions and Raw-Device TTY Compatibility Implementation Plan|Implementation Plan: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]
> - [[investigations/2026-12-19 - tty.hsm Permission Denied and Raw Character-Device ENOTTY|Investigation: Permission denied Opening /dev/tty.hsm* on Yocto Appliance]]
> - [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]]

---

## [Merged] — 2026-11-17: Declarative Kas Bundle Target Configuration & Strict RAUC Packaging Verification (Merged into main)

> [!NOTE]
> **Post-Merge Milestone**: Introduction of declarative Kas bundle target configuration (`kas-bundle.yml`), BitBake task target alignment (`update-bundle`), strict error propagation, dynamic machine forwarding, and post-build `.raucb` verification in the air-gapped embedded Linux operating system ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and knowledge vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian)) successfully merged into `main`. Permanently resolves BitBake task failure `Task do_update-bundle does not exist` on `hsm-image-prod`, eliminates error-swallowing fallback logic, and ensures reliable generation of cryptographically signed RAUC A/B system update bundles.
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merged Repositories & Commits**:
> - **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged `fix/yocto-bundle-task-target` into `main`
>   - Commit: [`ced9483`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`ced9483ce287c88b4b4443680bdae8e90dd21cee`) — *docs(bundle): document kas-bundle config, make bundle workflow, and ADR-0035 in README*
>   - Commit: [`a3a6ebc`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`a3a6ebc09e1281eb4fce9601871a29b02c885e6b`) — *fix(bundle): define kas-bundle config and refactor update-bundle packaging*
> - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `main`
>   - Commit: [`7e03f8a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) (`7e03f8aa4a6f91745b782a03912d7be3994676e4`) — *docs(yocto): document declarative kas bundle target, ADR-0035, and update guide*
> - **Branch Cleanup**: Feature branch `fix/yocto-bundle-task-target` cleanly merged into `main`, temporary branches pruned, and working trees verified clean on `main`.
>
> **Deliverable Scope & Changes**:
> 1. **Declarative Kas Bundle Manifest (`kas-bundle.yml`)**:
>    - Defined dedicated Kas configuration inheriting `kas-prod.yml` and targeting `update-bundle` recipe directly (`target: update-bundle`).
>    - Eliminated invalid task invocation `bitbake hsm-image-prod -c do_update-bundle` which triggered `ERROR: Task do_update-bundle does not exist`.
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
>
> **Associated Architecture & Decision Artifacts**:
> - [[Architecture/Decisions/ADR-0035 - Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification|ADR-0035: Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification]]
> - [[features/yocto-bundle-task-target|Feature Specification: Declarative Kas Bundle Target Configuration & Strict RAUC Packaging Verification]]
> - [[Specification/Fix BitBake do_update-bundle Task Failure During make yocto-bundle|Technical Specification: Fix BitBake do_update-bundle Task Failure During make yocto-bundle]]
> - [[Plan/Fix BitBake do_update-bundle Task Failure During make yocto-bundle Implementation Plan|Implementation Plan: Fix BitBake do_update-bundle Task Failure During make yocto-bundle]]
> - [[Development/Yocto Build and RAUC Update Guide|Operational Guide: Yocto Build and RAUC Update Guide]]
> - [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]]

---

## [Merged] — 2026-11-17: Shamir Key Format with Embedded Index and CRC32 Checksum (Merged into main)

> [!NOTE]
> **Post-Merge Milestone**: Introduction of canonical 75-character formatted custodian shares (`<index>-<64_hex_share>-<8_hex_crc32>`), fail-fast offline CRC-32 validation, and streamlined single masked prompt authentication ceremony across the host CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli)) and documentation vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian)) successfully merged into `main`. Protects hardware non-volatile retry counters against accidental lockout from transcription typos, prevents index disassociation on physical media, and maintains 100% wire-protocol invariance with nRF52840 firmware (`AT+SHARE`).
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merged Repositories & Commits**:
> - **Host Management CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: Merged PR [#3 (https://github.com/gpfister/hsm-cli/pull/3)](https://github.com/gpfister/hsm-cli/pull/3) into `main` (Branch pruned)
>   - Commit: [`4be49c7`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`4be49c7b3efd143f4045a47c0beeb101e0840806`) — *feat(cli): introduce checksummed Shamir custodian share format with fail-fast CRC32 validation (#3)*
> - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Merged PR [#1 (https://github.com/gpfister/hsm-obsidian/pull/1)](https://github.com/gpfister/hsm-obsidian/pull/1) into `main` (Branch pruned)
>   - Commit: [`1b038a2`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) (`1b038a249eabc0b2f90998cef827c3e14137633a`) — *docs(vault): formalize ADR-0034 and document checksummed Shamir shares (#1)*
> - **Branch Cleanup**: Both feature branches cleanly merged, remote and local feature branches pruned, and working trees verified clean on `main`.
>
> **Deliverable Scope & Changes**:
> 1. **Canonical 75-Character Custodian Share Format**:
>    - Defined canonical format: `<index>-<64_hex_share>-<8_hex_crc32>` where `<index>` is a single digit $[1, 5]$, `<64_hex_share>` is 32-byte cryptographic share in uppercase hex, and `<8_hex_crc32>` is 4-byte uppercase hex CRC-32.
>    - Bound custodian index directly to share data, permanently eliminating index disassociation on paper or metal backup media.
> 2. **Fail-Fast IEEE 802.3 CRC-32 Validation**:
>    - Computed standard IEEE 802.3 CRC-32 polynomial (`0xEDB88320`) over the 33-byte binary slice `[uint8(index) || 32_byte_share]`.
>    - Implemented `FormatCustodianShare(index, shareHex)`, `CalculateShareCRC32(index, shareHex)`, and `ParseCustodianShare(input)`.
>    - Defined explicit sentinel error taxonomy: `ErrInvalidShareFormat`, `ErrInvalidCustodianIndex`, `ErrInvalidShareHex`, `ErrInvalidShareChecksum`, and `ErrRawShareDetected`.
>    - Rejects legacy raw 64-character hex shares with actionable guidance to prevent accidental retry counter decrementing.
> 3. **Turn-by-Turn Ceremony Streamlining (`internal/usecases`, `internal/ui/cli`)**:
>    - `RunTurnByTurnInit`: Outputs canonical formatted shares to custodians during `gphsm device init --mode shamir`, along with custodian distribution and steel plate backup instructions.
>    - `RunTurnByTurnAuth`: Streamlines custodian turn to a single masked prompt (`Enter Custodian Secret Share (masked): `), parsing and validating the share offline before transmitting `AT+SHARE=<idx>,<shareHex>`.
>    - Eliminates multi-prompt friction (entering index cleartext then share masked) and protects hardware retry counters from typos.
> 4. **Wire-Protocol Invariance**:
>    - Maintained 100% wire compatibility with PCA10059 firmware command `AT+SHARE=<idx>,<shareHex>`.
>    - All formatting, parsing, and CRC-32 validation execute hermetically within host CLI domain logic with zero changes required in microcontroller firmware.
> 5. **Architecture & Documentation Formalization**:
>    - Formalized [[Architecture/Decisions/ADR-0034 - Shamir Key Format with Embedded Index and CRC32 Checksum|ADR-0034: Shamir Key Format with Embedded Index and CRC32 Checksum]].
>    - Authored [[Specification/Shamir Key Format with Embedded Index and CRC32 Checksum|Technical Specification]] and [[Plan/Shamir Key Format with Embedded Index and CRC32 Checksum Implementation Plan|Implementation Plan]].
>    - Authored [[features/shamir-share-format-crc32|Feature Specification]].
>    - Updated [[Development/CLI Reference|CLI Reference]] and `hsm-cli/README.md` with share format and single-prompt ceremony details.
>
> **Associated Architecture & Decision Artifacts**:
> - [[Architecture/Decisions/ADR-0034 - Shamir Key Format with Embedded Index and CRC32 Checksum|ADR-0034: Shamir Key Format with Embedded Index and CRC32 Checksum]]
> - [[Architecture/Decisions/ADR-0016 - Dual-Mode Authentication Architecture (PIN and Shamir Secret Sharing)|ADR-0016: Dual-Mode Authentication Architecture (PIN and Shamir Secret Sharing)]]
> - [[Architecture/Decisions/ADR-0017 - Host CLI Rebranding to gphsm and PKCS11 Refactoring to libgphsm|ADR-0017: Host CLI Rebranding to gphsm and PKCS#11 Refactoring to libgphsm]]
> - [[Architecture/Decisions/ADR-0019 - HSM Device Initialization and Dual-Mode Protocol Compatibility|ADR-0019: HSM Device Initialization and Dual-Mode Protocol Compatibility]]
> - [[features/shamir-share-format-crc32|Feature Specification: Shamir Custodian Share Format with CRC32 Checksum]]
> - [[Specification/Shamir Key Format with Embedded Index and CRC32 Checksum|Technical Specification: Shamir Key Format with Embedded Index and CRC32 Checksum]]
> - [[Plan/Shamir Key Format with Embedded Index and CRC32 Checksum Implementation Plan|Implementation Plan: Shamir Key Format with Embedded Index and CRC32 Checksum]]
> - [[Development/CLI Reference|CLI Reference: gphsm]]

---

## [Merged] — 2026-11-12: Persistent Authentication & User Account State Across Reboots (Merged into main)

> [!NOTE]
> **Post-Merge Milestone**: Targeted authentication state persistence, real-time atomic credential synchronization, label-based filesystem mounting, and persistent user home directory preservation for the air-gapped embedded Linux operating system ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and workspace root orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm)) successfully merged into `main`. Retains an immutable root filesystem (`read-only-rootfs`) with an ephemeral RAM tmpfs overlay over `/etc` (`/run/overlay/etc-upper`) to prevent configuration drift and guarantee clean RAUC A/B operating system updates, while securely persisting operator credentials (`/etc/shadow`, `/etc/passwd`, `/etc/group`, `/etc/gshadow`) to `/data/etc` (mode `0700`, owner `root:root`). Automatically seeds `/data/etc` on first boot, restores valid credentials on subsequent boots with corruption fallback to prevent lockout, synchronizes changes in real time via systemd path unit (`hsm-persist-auth.path`) and oneshot service (`hsm-persist-auth.service`) with atomic POSIX staging and `sync` flush, guarantees shutdown persistence via `ExecStop` flush hook, standardizes filesystem mounts on volume labels (`LABEL=data`, `LABEL=homefs`), and preserves operator home dotfiles (`.bashrc`, `.keymap`, `.wizard_completed`) across reboots.
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merged Repositories & Commits**:
> - **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged `feature/yocto-persist-auth-state` into `main`
>   - Commit: [`51fa045`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`51fa045f4af05a74408b0bb491a595b7dc05062a`) — *docs: add ADR-0032, ADR-0033, and auth persistence links to README*
>   - Commit: [`248daa4`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`248daa47cc15bb085d2f57f159dc843310878c6b`) — *feat(yocto): targeted auth persistence across reboots via /data/etc*
> - **Workspace Root Orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged `feature/yocto-persist-auth-state` into `main`
>   - Commit: [`966b004`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`966b004c15dfb7e6cafcf92aed0947f31bb7f853`) — *docs(workspace): document targeted authentication persistence and filesystem labeling*
> - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `main`
>   - Formalized [[Architecture/Decisions/ADR-0032 - Targeted Authentication State Persistence to data-etc with Ephemeral etc OverlayFS|ADR-0032]], [[Architecture/Decisions/ADR-0033 - Real-Time Atomic Credential Synchronization and Reboot-Shutdown Flushes|ADR-0033]], [[features/yocto-persist-auth-state|Feature Specification]], [[Specification/Persistent Authentication and User Account State Across Reboots|Technical Specification]], [[Plan/Persistent Authentication and User Account State Across Reboots Implementation Plan|Implementation Plan]], and updated [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]].
>
> **Deliverable Scope & Changes**:
> 1. **Filesystem Mount Standardization (`/etc/fstab`)**:
>    - Standardized partition mount declarations using volume labels: `LABEL=data` on `/data` and `LABEL=homefs` on `/home`.
>    - Eliminated reliance on static, brittle MMC device node paths (`/dev/mmcblk0p5`, `/dev/mmcblk0p6`).
> 2. **Targeted Authentication Persistence (`/data/etc`)**:
>    - Designated `/data/etc` (mode `0700`, `root:root`) as the dedicated credential store for `shadow`, `passwd`, `group`, and `gshadow`.
>    - Retained `/etc` as an ephemeral RAM tmpfs overlay (`/run/overlay/etc-upper`), preserving 100% rootfs immutability and preventing RAUC update configuration drift.
> 3. **Early Boot Seeding & Restoration (`hsm-setup-volatile.sh`)**:
>    - Verified `/data` mount; on first boot, seeds `/data/etc` from the clean rootfs template with strict mode and ownership enforcement (`0400 root:shadow` for shadow/gshadow, `0644 root:root` for passwd/group).
>    - On subsequent boots, restores `/data/etc/*` into active `/etc` overlay before PAM or login services start, restoring valid `sp_lstchg` password age and eliminating repetitive first-login password prompts.
>    - Implemented corruption fallback: empty or truncated files automatically fall back to base templates, preventing operator console lockout.
> 4. **Real-Time Atomic Synchronization & Pre-Unmount Shutdown Flush**:
>    - Deployed `hsm-persist-auth.path` monitoring `PathModified` on `/etc/{shadow,passwd,group,gshadow}`.
>    - Deployed oneshot `hsm-persist-auth.service` executing `/usr/local/bin/hsm-sync-auth.sh`.
>    - Implemented 4-phase atomic update pipeline: temporary PID-staging (`.<file>.tmp.$$`), permissions enforcement, backup rotation (`.bak`), POSIX `mv -f` atomic rename, and kernel `sync` flush to MMC storage.
>    - Declared `Conflicts=shutdown.target` and `ExecStop=/usr/local/bin/hsm-sync-auth.sh`, ensuring all pending in-memory credential changes are committed to disk before `/data` unmounts on shutdown or reboot.
> 5. **Persistent User Home Directory Retention**:
>    - In `hsm-setup-volatile.sh`, added `mountpoint -q /home` verification; skips ephemeral tmpfs mounting on `/home/hsmutil` when persistent `/home` (`LABEL=homefs`) is mounted.
>    - Retains operator shell preferences (`.bashrc`), keyboard layout (`.keymap`), and first-login wizard completion marker (`.wizard_completed`) across reboots.
>
> **Associated Architecture & Decision Artifacts**:
> - [[Architecture/Decisions/ADR-0032 - Targeted Authentication State Persistence to data-etc with Ephemeral etc OverlayFS|ADR-0032: Targeted Authentication State Persistence to /data/etc with Ephemeral /etc OverlayFS]]
> - [[Architecture/Decisions/ADR-0033 - Real-Time Atomic Credential Synchronization and Reboot-Shutdown Flushes|ADR-0033: Real-Time Atomic Credential Synchronization and Reboot/Shutdown Flushes]]
> - [[features/yocto-persist-auth-state|Feature Specification: Persistent Authentication & User Account State Across Reboots]]
> - [[Specification/Persistent Authentication and User Account State Across Reboots|Technical Specification: Persistent Authentication & User Account State Across Reboots]]
> - [[Plan/Persistent Authentication and User Account State Across Reboots Implementation Plan|Implementation Plan: Persistent Authentication & User Account State Across Reboots]]
> - [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]]

---

## [Merged] — 2026-11-12: Kernel Complete Network Stripping, Clean Sub-Repo Architecture, Environment Conditioning, and gphsm Workflow (Merged into main)

> [!NOTE]
> **Post-Merge Milestone**: Deep security hardening, sub-repository layout encapsulation, anti-forensic session protection, and tooling alignment for the air-gapped embedded Linux operating system ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and workspace root orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm)) successfully merged into `main`. Completely compiles out IPv4/IPv6 stacks (`# CONFIG_INET is not set`, `# CONFIG_IPV6 is not set`) and Netfilter packet filtering from the Linux kernel while preserving local socket IPC (`CONFIG_NET=y`, `CONFIG_UNIX=y`), purges user-space `nftables`, suppresses bash command history in production (`HISTFILE=/dev/null`, `HISTSIZE=0`, `set +o history`), conditions hostnames (`piKMS` prod vs `piKMS-dev` dev), encapsulates all Kas layer checkouts and caches inside `build/` (`build/repos`, `build/downloads`, `build/sstate-cache`), and packages `/usr/local/bin/gphsm` with the legacy `hsmutil` symlink permanently eliminated.
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merged Repositories & Commits**:
> - **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged `feature/yocto-network-strip-clean-layout` into `main`
>   - Commit: [`4d403f1`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`4d403f1b94c797f53c4612fa79a07156ef0fa42d`) — *docs: update README with network stripping, history conditioning, and ADR-0028-0031 links*
>   - Commit: [`6b69035`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`6b69035dc2c6b31315271346dfa81d752c72ecec`) — *feat(yocto): strip kernel network stacks, tidy subrepo layout, condition history and hostname*
> - **Workspace Root Orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged `feature/yocto-network-strip-clean-layout` into `main`
>   - Commit: [`4dc9461`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`4dc9461ecbc814ea34182e909cde260171b76d05`) — *docs(workspace): document kernel network stripping, encapsulated build layout, and gphsm alignment*
> - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `main`
>   - Formalized [[Architecture/Decisions/ADR-0028 - Complete Kernel Network Protocol Stripping|ADR-0028]], [[Architecture/Decisions/ADR-0029 - Production Session History Suppression and Environment-Conditioned Hostnames|ADR-0029]], [[Architecture/Decisions/ADR-0030 - Sub-Repository Workspace Cleanliness via Encapsulated Build Directory|ADR-0030]], [[Architecture/Decisions/ADR-0031 - gphsm Packaging Lifecycle and Complete Deprecation of hsmutil Symlink|ADR-0031]], [[features/yocto-network-strip-clean-layout|Feature Specification]], and updated [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]] and [[Architecture/Build Lifecycle and Workspace Clean Routines|Build Lifecycle and Workspace Clean Routines]].
>
> **Deliverable Scope & Changes**:
> 1. **Complete Kernel Network Protocol Stripping**:
>    - Disabled all IP protocol stacks (`# CONFIG_INET is not set`, `# CONFIG_IPV6 is not set`) and Netfilter packet filtering (`# CONFIG_NETFILTER is not set`, `# CONFIG_NF_TABLES is not set`) in `hardened.cfg`.
>    - Retained base socket infrastructure (`CONFIG_NET=y`) and UNIX domain sockets (`CONFIG_UNIX=y`) to maintain local IPC for `systemd` and `udev`.
>    - Purged `nftables` and `nftables-rules` from `hsm-image-base.bb` and deleted `meta-hsm-os/recipes-connectivity/nftables`.
>    - Guaranteed that calling `socket(AF_INET, ...)` raises `EAFNOSUPPORT`.
> 2. **Conditional Session History Deactivation**:
>    - In production mode (`HSM_DEV_MODE=0`), deployed `/etc/profile.d/99-hsm-history.sh` setting `HISTFILE=/dev/null`, `HISTSIZE=0`, `HISTFILESIZE=0`, and `set +o history` to eliminate forensic command, credential, or PIN leakage.
>    - In development mode (`HSM_DEV_MODE=1`), retained standard interactive bash history logging in `/home/hsmutil/.bash_history`.
> 3. **Environment-Conditioned Hostname Standardization**:
>    - Production builds configure `hostname:pn-base-files = "piKMS"` (`hsmutil@piKMS:~$`).
>    - Development builds configure `hostname:pn-base-files = "piKMS-dev"` (`hsmutil@piKMS-dev:~$`).
> 4. **Encapsulated Sub-Repository Build Layout**:
>    - Reconfigured `kas-project.yml` to clone all external layer repositories into `build/repos/<repo-name>`.
>    - Updated `scripts/run-kas.sh` to mount `build/downloads` and `build/sstate-cache`.
>    - Updated `Makefile` targets `clean` and `distclean` to purge `$(BUILD_DIR)` and container volume `rpi_yocto_hsm_tmp`.
>    - Simplified `.gitignore` to ignore `build/`, keeping repository root pristine.
> 5. **Canonical `gphsm` Packaging & Symlink Deprecation**:
>    - Refactored `recipes-support/gphsm/gphsm.bb` with dual local/git build workflows and installed `/usr/local/bin/gphsm`.
>    - Permanently eliminated the legacy `/usr/local/bin/hsmutil` symlink and removed `RPROVIDES:${PN} += "hsmutil"`.
>    - Preserved dedicated unprivileged system user `hsmutil` (`/home/hsmutil`) in `recipes-core/users/hsmutil-user.bb`.
>
> **Associated Architecture & Decision Artifacts**:
> - [[Architecture/Decisions/ADR-0028 - Complete Kernel Network Protocol Stripping|ADR-0028: Complete Kernel Network Protocol Stripping (Elimination of PF_INET and PF_INET6)]]
> - [[Architecture/Decisions/ADR-0029 - Production Session History Suppression and Environment-Conditioned Hostnames|ADR-0029: Production Session History Suppression and Environment-Conditioned Hostnames]]
> - [[Architecture/Decisions/ADR-0030 - Sub-Repository Workspace Cleanliness via Encapsulated Build Directory|ADR-0030: Sub-Repository Workspace Cleanliness via Encapsulated Build Directory]]
> - [[Architecture/Decisions/ADR-0031 - gphsm Packaging Lifecycle and Complete Deprecation of hsmutil Symlink|ADR-0031: gphsm Packaging Lifecycle and Complete Deprecation of hsmutil Symlink]]
> - [[features/yocto-network-strip-clean-layout|Feature Specification: Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow]]
> - [[Specification/Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow|Technical Specification: Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow]]
> - [[Plan/Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow Implementation Plan|Implementation Plan: Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow]]
> - [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]]
> - [[Architecture/Build Lifecycle and Workspace Clean Routines|Build Lifecycle and Workspace Clean Routines]]

---

## [Merged] — 2026-11-11: HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, piKMS Hostname Standardization, and gphsm CLI Alignment (Merged into main)

> [!NOTE]
> **Post-Merge Milestone**: Hardening, stealth console optimization, and CLI tooling alignment for the air-gapped embedded Linux operating system ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and workspace root orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm)) successfully merged into `main`. Enforces native Linux PAM first-login password expiration (`sp_lstchg=0`) with deduplicated setup wizard, completely deactivates U-Boot network drivers and commands (`no-net.cfg`), eliminates boot logos and suppresses HDMI console noise (`10-clean-console.conf`, `20-quiet-console.conf`), standardizes system identity to `piKMS`, and aligns application packaging to `/usr/local/bin/gphsm` with `/usr/local/bin/hsmutil` symlink.
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merged Repositories & Commits**:
> - **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged `feature/yocto-hardening-clean-console` into `main`
>   - Commit: [`624b6ba`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`624b6ba9039f98338c36088b734c0391bb20773a`) — *docs: document clean console, piKMS identity, and U-Boot network deactivation in README*
>   - Commit: [`9eb816e`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`9eb816e06b3aa1e14be261bc9b251ce7839352c2`) — *feat(yocto): align CLI packaging to gphsm and standardize piKMS identity*
>   - Commit: [`e634468`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`e634468cbbe714ea8ec36ca47a61d1983796d83a`) — *feat(yocto): eliminate console chatter, suppress boot logo, and deactivate u-boot network*
>   - Commit: [`ceba76d`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`ceba76d755737bc0f7a07bfd2d2a45d06ce59828`) — *feat(yocto): enforce password change natively via shadow and deduplicate wizard*
> - **Workspace Root Orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged `feature/yocto-hardening-clean-console` into `main`
>   - Commit: [`8487738`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`8487738798f964e15df29034696a5e83d9c47eeb`) — *docs(workspace): document piKMS appliance identity, stealth console, and gphsm CLI alignment*
> - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `main`
>   - Formalized [[Architecture/Decisions/ADR-0024 - Native Shadow PAM Password Expiration vs First-Login Wizard Deduplication|ADR-0024]], [[Architecture/Decisions/ADR-0025 - Complete U-Boot Network Subsystem Deactivation in Air-Gapped Appliance|ADR-0025]], [[Architecture/Decisions/ADR-0026 - HDMI Console Noise Suppression and Log Level Hardening|ADR-0026]], [[Architecture/Decisions/ADR-0027 - Appliance Identity Standardization to piKMS and CLI Packaging Alignment to gphsm|ADR-0027]], [[features/yocto-hardening-clean-console-pikms|Feature Specification]], and updated [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]].
>
> **Deliverable Scope & Changes**:
> 1. **Native PAM Password Expiration & Wizard Deduplication**:
>    - Set `sp_lstchg = 0` in `/etc/shadow` via `shadow_%.bbappend`, enabling native Linux PAM (`pam_pwquality.so`) to enforce immediate initial password rotation upon login.
>    - Purged duplicate ~130-line bash password verification loop from `first-login-wizard.sh`, leaving a streamlined 2-step setup: Step 1 Keyboard layout (`loadkeys`), Step 2 System locale & UTC timezone.
> 2. **Complete U-Boot Network Deactivation**:
>    - Introduced `recipes-bsp/u-boot/files/no-net.cfg` stripping `CONFIG_NET`, `CONFIG_CMD_DHCP`, `CONFIG_CMD_PING`, `CONFIG_CMD_TFTPBOOT`, `CONFIG_CMD_NFS`, and network drivers across both dev and prod images.
>    - Guarantees zero network attack surface at early bootloader stage.
> 3. **HDMI Console Noise Suppression & Stealth Hardening**:
>    - Stripped framebuffer boot logos (`# CONFIG_LOGO is not set` in `hardened.cfg`) and added `logo.nologo vt.global_cursor_default=1` to kernel cmdlines.
>    - Implemented `recipes-core/clean-console/clean-console.bb` packaging `/etc/systemd/system.conf.d/10-clean-console.conf` (`LogLevel=notice`, `LogTarget=journal`, `ShowStatus=no`, `LogColor=no`) and `/etc/sysctl.d/20-quiet-console.conf` (`kernel.printk = 1 1 1 1`).
> 4. **Appliance Identity Standardization (`piKMS`)**:
>    - Configured `hostname:pn-base-files = "piKMS"` in `kas-project.yml`, ensuring uniform operator prompts (`hsmutil@piKMS:~#` / `hsmutil@piKMS:~$`) across the board.
> 5. **Canonical CLI Packaging (`gphsm`)**:
>    - Created `recipes-support/gphsm/gphsm.bb` packaging `/usr/local/bin/gphsm` as the primary executable and establishing backward-compatible symlink `/usr/local/bin/hsmutil`.
>    - Preserved unprivileged operator account `hsmutil:users` and home directory `/home/hsmutil`.
>
> **Associated Architecture & Decision Artifacts**:
> - [[Architecture/Decisions/ADR-0024 - Native Shadow PAM Password Expiration vs First-Login Wizard Deduplication|ADR-0024: Native Shadow PAM Password Expiration vs First-Login Wizard Deduplication]]
> - [[Architecture/Decisions/ADR-0025 - Complete U-Boot Network Subsystem Deactivation in Air-Gapped Appliance|ADR-0025: Complete U-Boot Network Subsystem Deactivation in Air-Gapped Appliance]]
> - [[Architecture/Decisions/ADR-0026 - HDMI Console Noise Suppression and Log Level Hardening|ADR-0026: HDMI Console Noise Suppression and Log Level Hardening]]
> - [[Architecture/Decisions/ADR-0027 - Appliance Identity Standardization to piKMS and CLI Packaging Alignment to gphsm|ADR-0027: Appliance Identity Standardization to piKMS and CLI Packaging Alignment to gphsm]]
> - [[features/yocto-hardening-clean-console-pikms|Feature Specification: HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment]]
> - [[Specification/HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment|Technical Specification: HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment]]
> - [[Plan/HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment Implementation Plan|Implementation Plan: HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment]]
> - [[Architecture/07 - Air-Gapped RPi HSM OS Architecture|07 - Air-Gapped RPi HSM OS Architecture]]

---

## [Merged] — 2026-11-11: Yocto 6.1 (Blacksail) Upgrade, HW-084 (DS3231) RTC Integration, and Workspace Distclean Automation (Merged into main)

> [!NOTE]
> **Post-Merge Milestone**: Full modernization of the air-gapped embedded Linux operating system ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) and workspace build orchestration successfully merged into `main`. Upgrades build manifests to Yocto Project 6.1 (`blacksail`) and BitBake 2.20, eliminates deprecated syntax (`*_OPTED_OUT`), enforces `${UNPACKDIR}` compliance, and integrates the battery-backed **HW-084 (Maxim DS3231SN)** hardware Real-Time Clock module over primary I2C-1 (Pins 1, 3, 5, 9) for high-precision air-gapped timekeeping. Establishes atomic `make distclean` and `make yocto-distclean` routines with container volume (`rpi_yocto_hsm_tmp`) purging.
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merged Repositories & Commits**:
> - **Air-Gapped Embedded Linux OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Merged `feature/yocto-6.1-blacksail-rtc-distclean` into `main`
>   - Commit: [`259b65c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`259b65c28e833ddca240f95c02bcfb1c1b18ca0e`) — *docs: pre-merge update for HW-084 RTC, distclean, and vault links*
>   - Commit: [`76959a2`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`76959a20305fd128a58270d7f99164c6378d6c28`) — *feat(yocto): modernize kas manifest, integrate HW-084 DS3231 RTC, and add distclean*
> - **Workspace Root Orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged `feature/yocto-6.1-blacksail-rtc-distclean` into `main`
>   - Commit: [`37232ce`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`37232ce836d97f0805b55c804b023677f29887b1`) — *docs: pre-merge documentation update for Yocto 6.1, HW-084 RTC, and distclean*
>   - Commit: [`b337753`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`b33775327f4c70ac937e659aed471f7aea2342f0`) — *build(make): add yocto-distclean forward and hook into distclean*
> - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `main`
>   - Formalized [[Architecture/Decisions/ADR-0021 - Hardware I2C-1 Bus Mapping for HW-084 DS3231 RTC Module|ADR-0021]], [[Architecture/Decisions/ADR-0022 - RTC-Aware Informational Login Prompt with Transactional Hardware Clock Sync|ADR-0022]], [[Architecture/Decisions/ADR-0023 - Container Volume and Workspace Cache Purging during Distclean|ADR-0023]], [[Architecture/08 - Air-Gapped Time Synchronization and Hardware RTC Architecture|08 - Time Synchronization Architecture]], [[Architecture/Build Lifecycle and Workspace Clean Routines|Build Lifecycle Architecture]], and [[Hardware/HW-084 DS3231 Real-Time Clock Module|HW-084 Hardware Specification]].
>
> **Deliverable Scope & Changes**:
> 1. **Kas Project Modernization & Yocto 6.1 Alignment**:
>    - Converted `DISTRO_FEATURES_OPTED_OUT += "sysvinit"` to `DISTRO_FEATURES:remove = "sysvinit"`.
>    - Removed redundant `MACHINE_FEATURES_OPTED_OUT += "bluetooth wifi"` in `kas-project.yml`.
>    - Enforced `LAYERSERIES_COMPAT` overrides for `meta-raspberrypi` and `meta-rauc` tracking `master`.
>    - Verified `${UNPACKDIR}` compliance and Linux 6.12+ compatibility in `nrf52840-hsm-kmod`.
> 2. **HW-084 (Maxim DS3231SN) Hardware RTC Integration**:
>    - Enabled in-kernel `CONFIG_RTC_DRV_DS1307=y`, `CONFIG_RTC_HCTOSYS=y`, `CONFIG_RTC_HCTOSYS_DEVICE="rtc0"`, `CONFIG_I2C=y`, and `CONFIG_I2C_BCM2835=y` in `hardened.cfg`.
>    - Injected `ENABLE_I2C = "1"` and `dtoverlay=i2c-rtc,ds3231` into `/boot/config.txt` via `rpi-config_%.bbappend`.
>    - Added diagnostic utility `i2c-tools` (`/usr/sbin/i2cdetect`) to image manifest.
> 3. **RTC-Aware Login Calibration & SUID Dual-Sync**:
>    - Refactored `clock-setup.sh` to probe `/dev/rtc0` via `hwclock -u -r` and present an informative banner.
>    - Implemented Enter-to-keep shortcut: pressing `[Enter]` retains valid RTC time without typing overhead.
>    - Extended setuid root helper `hsm-set-date.c` with `<linux/rtc.h>` `ioctl(RTC_SET_TIME)` to atomically update both kernel system time (`settimeofday`) and `/dev/rtc0` hardware registers.
> 4. **Two-Tier Workspace Distclean Automation**:
>    - Implemented `make distclean` in `hsm-yocto-offgrid-rpi/Makefile` purging `build/`, `downloads/`, `sstate-cache/`, Kas layer clones, and container volume `rpi_yocto_hsm_tmp`.
>    - Added `yocto-distclean` forward target in root `Makefile` and chained into root `make distclean`.
>
> **Associated Architecture & Decision Artifacts**:
> - [[Architecture/Decisions/ADR-0021 - Hardware I2C-1 Bus Mapping for HW-084 DS3231 RTC Module|ADR-0021: Hardware I2C-1 Bus Mapping for HW-084 DS3231 RTC Module]]
> - [[Architecture/Decisions/ADR-0022 - RTC-Aware Informational Login Prompt with Transactional Hardware Clock Sync|ADR-0022: RTC-Aware Informational Login Prompt with Transactional Hardware Clock Sync]]
> - [[Architecture/Decisions/ADR-0023 - Container Volume and Workspace Cache Purging during Distclean|ADR-0023: Container Volume and Workspace Cache Purging during Distclean]]
> - [[Architecture/08 - Air-Gapped Time Synchronization and Hardware RTC Architecture|08 - Air-Gapped Time Synchronization and Hardware RTC Architecture]]
> - [[Architecture/Build Lifecycle and Workspace Clean Routines|Build Lifecycle and Workspace Clean Routines]]
> - [[Hardware/HW-084 DS3231 Real-Time Clock Module|HW-084 DS3231 Real-Time Clock Module]]
> - [[Specification/Yocto 6.1 Blacksail Upgrade, HW-084 DS3231 RTC Integration and Workspace Distclean|Technical Specification: Yocto 6.1 Blacksail Upgrade, HW-084 RTC & Distclean]]
> - [[Plan/Yocto 6.1 Blacksail Upgrade, HW-084 DS3231 RTC Integration and Workspace Distclean Implementation Plan|Implementation Plan: Yocto 6.1 Blacksail Upgrade, HW-084 RTC & Distclean]]
> - [[features/yocto-blacksail-rtc-and-distclean|Feature Specification: Yocto 6.1 (Blacksail), HW-084 (DS3231) RTC & Workspace Distclean]]

---

## [Merged] — 2026-11-06: Retirement of Backward-Compatible Binary Symlinks and Native macOS USB Discovery (Merged into main via CLI PR #2 & Root PR #3)

> [!NOTE]
> **Post-Merge Milestone**: Formal retirement of transitional build-time binary symlinks (`bin/gphsms`, `bin/hsmutil`, `bin/hsmutils`) in `hsm-cli/bin` and removal of legacy symlink references from workspace docs and test runner successfully merged into `main`. Establishes `gphsm` as the sole canonical binary executable across the workspace. Introduction of platform-tailored compilation: macOS builds with `CGO_ENABLED=1` linking Apple IOKit/CoreFoundation for native hardware USB discovery, while Linux and Windows builds remain 100% hermetic static binaries (`CGO_ENABLED=0`).
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Pull Requests & Merged Commits**:
> - **Host Administration CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: Merged PR [#2 (https://github.com/gpfister/hsm-cli/pull/2)](https://github.com/gpfister/hsm-cli/pull/2) into `main`
>   - Commit: [`7341531`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`7341531a7836365f5a896587c6aa5673ec4976c6`) — *refactor(cli): remove build-time binary symlinks and retire fallback discovery (#2)*
> - **Workspace Root Orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged PR [#3 (https://github.com/gpfister/hsm/pull/3)](https://github.com/gpfister/hsm/pull/3) into `main`
>   - Commit: [`48d1ad9`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`48d1ad9f0868f1c8413b827cb6305a2f58e1cfec`) — *chore(workspace): remove legacy symlink references from docs and test runner (#3)*
> - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `main`
>   - Synchronized [[Architecture/Decisions/ADR-0020 - Retirement of Backward-Compatible Binary Symlinks and Native macOS USB Discovery|ADR-0020]], [[Development/CLI Reference|CLI Reference]], [[git-status|Workspace Git Status]], and [[Changelog|Release Changelog]].
>
> **Deliverable Scope & Changes**:
> 1. **Retirement of Build-Time Symlinks**:
>    - Removed `ln -sf` symlink creation (`gphsms`, `hsmutil`, `hsmutils`) from [`hsm-cli/Makefile`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/Makefile).
>    - Updated `make clean` to remove compiled binaries cleanly.
> 2. **Native macOS USB Discovery & Platform Compilation Matrix**:
>    - macOS (Darwin): Built with `CGO_ENABLED=1` and `-ldflags="-w"` for dynamic linkage to `libSystem`, `IOKit`, and `CoreFoundation`. Enables direct, native USB hardware device filtering (`0x1209:0x0001`) and BLE serial number extraction via `go.bug.st/serial/enumerator`.
>    - Linux & Windows: Built with `CGO_ENABLED=0` and `-ldflags="-s -w"` guaranteeing 100% hermetic static binaries with zero external C dynamic library dependencies.
> 3. **Obsolete Serial Fallback Pruning**:
>    - Deleted heuristic serial fallback (`internal/infra/serial/discovery_fallback.go`) in `hsm-cli`, unifying enumeration through `discovery_enumerator.go`.
>    - Added unit test suite in `internal/infra/serial/discovery_test.go` validating VID/PID matching and sorting.
> 4. **In-Process Ergonomic Aliases**:
>    - Preserved operator muscle memory within `gphsm`: `gphsm devices`, `gphsm ls`, `gphsm auth`, and hidden root-level commands (`info`, `reset`, `lock`, `init`, `status`, `firmware`, `auth`).
> 5. **Root Integration Test & Documentation Alignment**:
>    - Updated [`scripts/run_integration_tests.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/scripts/run_integration_tests.sh) to invoke `CLI_BIN="${CLI_DIR}/bin/gphsm"` exclusively, removing obsolete fallback checks for `bin/hsmutil`.
>    - Synchronized workspace root [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/README.md), [`AGENTS.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/AGENTS.md), and `hsm-cli` documentation.
>
> **Associated Architecture & Decision Artifacts**:
> - [[Architecture/Decisions/ADR-0020 - Retirement of Backward-Compatible Binary Symlinks and Native macOS USB Discovery|ADR-0020: Retirement of Backward-Compatible Binary Symlinks and Native macOS USB Discovery]]
> - [[Development/CLI Reference|CLI Reference: gphsm]]

---

## [Merged] — 2026-11-06: HSM Device Initialization and Dual-Mode Protocol Compatibility (Merged into main via CLI PR #1 & Root PR #2)

> [!NOTE]
> **Post-Merge Milestone**: Interoperability hardening and protocol compatibility across the dual-mode HSM ecosystem successfully merged into `main`. Enables reliable device initialization in both modern and legacy firmware builds, line parser prefix unification (`+INIT:` and `+SHARE:`), typed hardware CME error code translations (41, 42, 103), end-to-end CLI integration testing in Phase C, and verified in-place streaming DFU deployment on physical hardware.
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Pull Requests & Merged Commits**:
> - **Host Administration CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: Merged PR [#1 (https://github.com/gpfister/hsm-cli/pull/1)](https://github.com/gpfister/hsm-cli/pull/1) into `main`
>   - Commit: [`7edc9ba`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`7edc9ba9c0fa4c3bdba309f069c4f33baba0b4f9`) — *fix(cli): add AT+INIT=1 fallback, dual-prefix parsing, and CME errors 41/42/103 (#1)*
> - **Root Workspace Orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged PR [#2 (https://github.com/gpfister/hsm/pull/2)](https://github.com/gpfister/hsm/pull/2) into `main`
>   - Commit: [`a963023`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`a9630231e5ba5009b4c5727e4370da03c5d0ead8`) — *test(scripts): add end-to-end CLI dual-mode init, status, and exclusivity tests to Phase C (#2)*
> - **Embedded Firmware ([`hsm-ncs-firmware`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware))**: Verified on `main`
>   - Commit: [`7f516bd`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) (`7f516bdd7bf080819e45e5bbbd2b39e58c80eca8`) — *docs(firmware): document dual-mode authentication in README*
>   - Production signed firmware rebuilt ([`zephyr.signed.bin`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware/build-prod/app/zephyr/zephyr.signed.bin)) and verified via in-place DFU streaming upgrade against connected physical PCA10059 dongle.
> - **Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Branch `main`
>   - Synchronized [[Architecture/Decisions/ADR-0019 - HSM Device Initialization and Dual-Mode Protocol Compatibility|ADR-0019]], [[Plan/HSM Device Initialization and Dual-Mode Protocol Compatibility Implementation Plan|Implementation Plan]], [[Specification/HSM Device Initialization and Dual-Mode Protocol Compatibility|Technical Specification]], and [[features/hsm-device-initialization-and-dual-mode-protocol-compatibility|Feature Specification]].
>
> **Deliverable Scope & Changes**:
> 1. **Unsupported Command Fallback**:
>    - Intercepts `+CME ERROR: 8` (`ErrCommandUnsupported`) on `AT+INIT=SHAMIR` and transparently falls back to canonical legacy `AT+INIT=1`.
>    - Eliminates the non-standard `AT+INIT=THRESHOLD,3,5` fallback call.
> 2. **Multi-Prefix Line Parsing**:
>    - Initialization shares: accepts both `+INIT:` and `+SHARE:` line prefixes.
>    - Custodian share submissions: parses intermediate commitment status lines `+SHARE: <count>/3 ACCEPTED,WORD="..."` alongside `+COMMIT:` and `+WORD:`.
> 3. **Hardware CME Error Code Mapping**:
>    - Code 41 (`CME_ERR_ALREADY_CONFIGURED`) &rarr; `ErrAlreadyConfigured`.
>    - Code 42 (`CME_ERR_INVALID_AUTH_MODE`) &rarr; `ErrInvalidAuthMode`.
>    - Code 103 (`CME_ERR_DUPLICATE_SHARE`) &rarr; `ErrDuplicateShare`.
> 4. **End-to-End Test Suite Automation**:
>    - Added comprehensive Phase C CLI execution steps in `scripts/run_integration_tests.sh`: PIN init, duplicate init rejection, unlock, factory reset, Shamir init with share parsing, PIN unlock rejection in Shamir mode, and reset restoration.
>    - Test suite passing 100% across Phase A (16/16 AT checks), Phase B (PKCS#11 mock runner), and Phase C (CLI test suite).
> 5. **Physical Hardware Verification**:
>    - Verified physical PCA10059 dongle streaming DFU upgrade via `gphsm device firmware update --file ...` and confirmed dual-mode readiness on hardware.
>
> **Associated Architecture & Specification Artifacts**:
> - [[Architecture/Decisions/ADR-0019 - HSM Device Initialization and Dual-Mode Protocol Compatibility|ADR-0019: HSM Device Initialization and Dual-Mode Protocol Compatibility]]
> - [[features/hsm-device-initialization-and-dual-mode-protocol-compatibility|Feature Specification: HSM Device Initialization and Dual-Mode Protocol Compatibility]]
> - [[Specification/HSM Device Initialization and Dual-Mode Protocol Compatibility|Technical Specification: HSM Device Initialization and Dual-Mode Protocol Compatibility]]
> - [[Plan/HSM Device Initialization and Dual-Mode Protocol Compatibility Implementation Plan|Implementation Plan: HSM Device Initialization and Dual-Mode Protocol Compatibility]]
> - [[investigations/2026-11-06 - HSM Device Initialization Failure|Issue Assessment: 2026-11-06 - HSM Device Initialization Failure]]

---

## [Merged] — 2026-11-06: Sub-Repository Renaming to hsm-pkcs11 with libgphsm ABI Invariance (Merged into main via PR #1)

> [!NOTE]
> **Post-Merge Milestone**: Standardization and harmonization of the PKCS#11 sub-repository naming across the multi-repository workspace by renaming the repository to **`hsm-pkcs11`** (remote: `gpfister/hsm-pkcs11`) while strictly preserving dynamic provider library ABI compatibility (`libgphsm.dylib` / `.so` / `.dll`). Successfully merged into `main` via PR #1 (squashed commit: `81d2cb9`), with working tree clean on `main` and all test suites passing 100%.
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Pull Request & Commits**:
> - **Workspace Root ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Merged PR [#1 (https://github.com/gpfister/hsm/pull/1)](https://github.com/gpfister/hsm/pull/1) into `main`
>   - Squashed Commit: [`81d2cb9`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`81d2cb9`) — *chore(workspace): standardize PKCS#11 sub-repo to hsm-pkcs11 (#1)*
>   - Branch Cleanup: Local and remote `task/rename-subrepo-hsm-pkcs11` deleted and pruned.
> - **PKCS#11 Sub-Repo ([`hsm-pkcs11`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-pkcs11))**: Reconfigured git origin to `git@github.com:gpfister/hsm-pkcs11.git` tracking `main`.
> - **Documentation Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Post-merge synchronization across index, feature notes, specs, implementation plans, git status, and changelog.
>
> **Deliverable Scope & Changes**:
> 1. **GitHub Remote & Filesystem Alignment**:
>    - Renamed GitHub repository `gpfister/hsm-libpkcs11` to `gpfister/hsm-pkcs11`.
>    - Moved sub-repository directory `libgphsm/` to `hsm-pkcs11/` and updated git origin URL.
> 2. **Root Workspace Automation & Tooling**:
>    - [`Makefile`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/Makefile): Updated `SUBREPOS` and `LIBPKCS11_DIR` variable to `hsm-pkcs11`.
>    - [`.gitignore`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/.gitignore): Added `/hsm-pkcs11/` exclusion with backward-compatible legacy entries retained.
>    - [`scripts/worktree.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/scripts/worktree.sh): Aligned `SUBREPOS` array to `hsm-pkcs11`.
>    - [`scripts/run_integration_tests.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/scripts/run_integration_tests.sh): Aligned `P11_DIR` to `${WORKSPACE_ROOT}/hsm-pkcs11`.
> 3. **Workspace Documentation**:
>    - Root [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/README.md) and [`AGENTS.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/AGENTS.md) updated to reference `hsm-pkcs11/`.
> 4. **Strict ABI & Binary Invariance**:
>    - Preserved `libgphsm.dylib`, `libgphsm.so`, `libgphsm.dll` binary names and CMake target properties (`OUTPUT_NAME "gphsm"`, `PREFIX "lib"`).
>    - 100% test pass rate across `make libpkcs11-build`, `make libpkcs11-test`, and `make integration-test`.
>
> **Associated Architecture & Specification Artifacts**:
> - [[Architecture/Decisions/ADR-0018 - Sub-Repository Renaming to hsm-pkcs11 with libgphsm ABI Invariance|ADR-0018: Sub-Repository Renaming to hsm-pkcs11 with libgphsm ABI Invariance]]
> - [[features/subrepo-rename-hsm-pkcs11|Feature Specification: Sub-Repository Renaming to hsm-pkcs11]]
> - [[Specification/Sub-Repository Renaming to hsm-pkcs11|Technical Specification: Sub-Repository Renaming to hsm-pkcs11]]
> - [[Plan/Sub-Repository Renaming to hsm-pkcs11 Implementation Plan|Implementation Plan: Sub-Repository Renaming to hsm-pkcs11]]

---

## [Merged] — 2026-11-05: HSM Dual-Mode Authentication, CLI Renaming (gphsm), and PKCS#11 Refactoring (libgphsm) (Merged into main)

> [!NOTE]
> **Post-Merge Milestone**: Multi-repository delivery of HSM dual-mode authentication, host CLI rebranding (`gphsm`), pure-Go PAM pwquality password validation, and PKCS#11 provider refactoring (`libgphsm`) successfully merged into `main` across all target repositories. All feature and task branches were merged, working trees clean on `main`, and 100% test passage achieved across firmware CTest, CLI unit tests, and the end-to-end multi-phase integration test suite (`make integration-test`).
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merge Details Across Repositories**:
> - **Firmware Subsystem ([`hsm-ncs-firmware`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware))**: `feature/dual-mode-auth` merged into `main` (`e03c9bb..7f516bd`). Working tree clean on `main`.
> - **PKCS#11 Provider Library ([`libgphsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/libgphsm))**: `task/rename-libgphsm-dual-mode` merged into `main` (`9c54759..d25adea`). Working tree clean on `main`.
> - **Host Management CLI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: `feature/gphsm-dual-mode` merged into `main` (`6c8781c..14ea65f`). Working tree clean on `main`.
> - **Root Workspace Orchestrator ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: `task/dual-mode-workspace-alignment` merged into `main` (`58b82c0..2848d50`). Working tree clean on `main`.
> - **Central Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Post-merge status, branch tracking, and release records synchronized on `main`.
>
> **Verification & Integration Results**:
> - **Firmware Unit Tests**: `ctest` passed 100% across keystore dual-mode state, NVS persistence, and AT command dispatch.
> - **CLI Verification**: `go test ./...` passed cleanly across domain, infra, and UI packages.
> - **End-to-End Integration Tests (`make integration-test`)**:
>   - **Phase A**: 16/16 AT protocol & ceremony steps passed (probing, status queries, PIN/Shamir initialization, auth mutual exclusivity, key operations, factory reset zeroization).
>   - **Phase B**: `libgphsm` PKCS#11 mock suite passed 100%.
>   - **Phase C**: `gphsm` CLI test suite passed 100%.
>
> **Key Deliverables & Architectural Enhancements**:
> 1. **Firmware Dual-Mode Authentication Keystore (`auth_method_t`)**:
>    - Distinct keystore methods: `NONE` (unconfigured), `PIN` (passphrase mode), `SHAMIR` (3-of-5 threshold mode) with persistent NVS storage.
>    - Extended PIN storage supporting up to 64 bytes with 16-byte random salt and SHA-256 hash.
>    - Dedicated initialization endpoints: `AT+INIT=PIN,<pin>` and `AT+INIT=SHAMIR` with re-initialization guards (`+CME ERROR: 41`).
>    - Comprehensive status output via `AT+STATUS?` (`CONFIGURED`, `AUTH`, `METHOD`, `RETRIES`, `KEYCOUNT`).
>    - Mutual exclusivity enforcement between `AT+AUTH` and `AT+SHARE` (`+CME ERROR: 42`).
>    - Zeroization in `AT+RESET` / `AT+FACTORYRESET` resetting salt, hash, keys, and restoring unconfigured state.
> 2. **PKCS#11 Provider Library Refactoring (`libgphsm`)**:
>    - Repository and library renamed to `libgphsm` emitting `libgphsm.{dylib,so,dll}`.
>    - Dual-mode token flags: sets `CKF_PROTECTED_AUTHENTICATION_PATH` in Shamir mode.
>    - Adapted `C_Login` to recognize external pre-authentication (`AUTH == 1`) in Shamir mode without requiring in-band PIN entry.
>    - Clean CMake and Makefile integration with updated CTest mock suite.
> 3. **Host CLI Rebranding to `gphsm` (`hsm-cli`)**:
>    - Rebranded executable to `gphsm` with backward-compatible `hsmutil` and `hsmutils` symlinks.
>    - Dual-mode initialization wizard (`gphsm device init`) with interactive TTY prompts for PIN vs Shamir mode.

>    - Embedded pure-Go `pam_pwquality` validation enforcing Yocto appliance password complexity.
>    - Auto-detecting `gphsm unlock` (alias `auth`) handling PIN prompts and custodian share ceremonies.
>    - Purged legacy internal `p11` diagnostic commands and dynamic PKCS#11 loaders.
>    - Homogeneous migration validation ensuring `source.METHOD == target.METHOD`.
> 4. **Root Workspace & Multi-Repository Orchestration**:
>    - Makefile targets updated: `cli-build`, `libpkcs11-build`, `libpkcs11-test`, `make integration-test`.
>    - Updated `scripts/mock_hsm_pty.py` to support dual-mode initialization, mutual exclusivity, and extended status responses.
>    - Updated `scripts/run_integration_tests.sh` and `scripts/test_at_client.py` covering all dual-mode auth paths.
>
> ### Deliverables & Architecture Records
> - **Commits**:
>   - Firmware: [`7f516bd`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) — *docs(firmware): document dual-mode authentication in README*
>   - PKCS#11: [`d25adea`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/libgphsm) — *docs(p11): align protocol ID reference with ADR-0013 in README*
>   - CLI: [`14ea65f`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) — *feat(cli): rebrand to gphsm, add dual-mode auth, pwquality PIN validation, and purge p11*
>   - Root: [`2848d50`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) — *docs(workspace): update root README and AGENTS.md for gphsm, libgphsm, and dual-mode auth*
> - **ADRs Formalized**:
>   - [[Architecture/Decisions/ADR-0016 - Dual-Mode Authentication Architecture (PIN and Shamir Secret Sharing)|ADR-0016: Dual-Mode Authentication Architecture (PIN and Shamir Secret Sharing)]]
>   - [[Architecture/Decisions/ADR-0017 - Host CLI Rebranding to gphsm and PKCS11 Refactoring to libgphsm|ADR-0017: Host CLI Rebranding to gphsm and PKCS#11 Refactoring to libgphsm]]
> - **Technical Specification**: [[Specification/HSM Dual-Mode Authentication, CLI Renaming (gphsm), and PKCS11 Refactoring|Technical Specification: HSM Dual-Mode Authentication, CLI Renaming (gphsm), and PKCS#11 Refactoring]]
> - **Feature Note**: [[features/dual-mode-auth-gphsm-and-libgphsm-refactoring|Dual-Mode Authentication, CLI Rebranding (gphsm) & PKCS#11 Refactoring (libgphsm)]]
> - **Implementation Plan**: [[Plan/HSM Dual-Mode Authentication, CLI Renaming (gphsm), and PKCS11 Refactoring Implementation Plan|Implementation Plan: HSM Dual-Mode Authentication, CLI Renaming (gphsm), and PKCS#11 Refactoring]]
> - **CLI Reference**: [[Development/CLI Reference|CLI Reference (gphsm)]]
> - **Status Note**: [[git-status|Workspace Git Status & Repository Topologies]]

---

## [Merged] — 2026-11-05: HSM CLI Restructuring, Static Compilation, Bubble Tea UX & PKCS#11 Equivalence (Merged into main)

> [!NOTE]
> **Post-Merge Milestone**: Comprehensive restructuring of the host management CLI (`hsmutil`) successfully merged into `main` in [`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli). Feature branch `feature/cli-restructuring-bubbletea-pkcs11` was fast-forward merged (`189c7fd..6c8781c`), working tree clean, and all packages passed verification suites (`go test ./...`).
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merge Details**:
> - **Repository**: [`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli)
> - **Source Branch**: `feature/cli-restructuring-bubbletea-pkcs11`
> - **Target Branch**: `main`
> - **Merge Status**: Fast-forward merged (`189c7fd..6c8781c`)
> - **Working Tree**: Clean across all workspace repositories
> - **Verification**: `go test ./...` passed cleanly 100% across all packages
>
> **Key Deliverables & Architectural Enhancements**:
> 1. **Resource Command Hierarchy**: Reorganized commands under `hsmutil device <subcommand>` (`list`, `info`, `init`, `lock`, `reset`, `status`, `migrate`, `firmware`) and `hsmutil key <subcommand>` (`list`, `generate`, `pubkey`, `sign`, `migrate`), with clean top-level utilities (`unlock`, `echo`, `random`, `pkcs11`).
> 2. **Non-Breaking Backward Compatibility**: Preserved legacy root commands (`info`, `reset`, `lock`, `init`, `status`, `firmware`, `auth`) as hidden aliases on `rootCmd`.
> 3. **Ergonomic Aliases & Pluralization**: Added visible alias `hsmutil devices -> hsmutil device list` and Makefile relative symlink `bin/hsmutils -> bin/hsmutil`.
> 4. **Pruned Deprecated Code**: Removed unmaintained monolithic full-screen dashboard (`hsmutil tui`, `internal/ui/tui/`) and redundant embedded test runner (`hsmutil test`).
> 5. **Renamed Auth to Unlock**: Renamed `auth` command to `unlock` with `auth` retained as convenience alias.
> 6. **Terminology Neutrality**: Replaced `nrf52840` references with generic HSM USB Key / device across all user-facing CLI text and help messages per [[Architecture/Decisions/ADR-0014 - Documentation Terminology Generalization to Generic HSM USB Key|ADR-0014]].
> 7. **Bubble Tea Micro-Components**: Integrated Charm's Bubble Tea micro-components (`bubbles/textinput` for masked password bullets `••••••` during `unlock`, `bubbles/progress` for animated gradient DFU transfer bar during `device firmware update`) with automatic TTY detection and clean headless fallback.
> 8. **Static Binary Compilation**: Enforced `CGO_ENABLED=0` across all Makefile targets for zero-dependency portability across host and cross-compilation platforms (`darwin/arm64`, `linux/arm64`, `linux/amd64`, `windows/arm64`, `windows/amd64`).
> 9. **PKCS#11 Parity & Matrix**: Formalized complete equivalence matrix and GAP analysis against OpenSC `pkcs11-tool`.
>
> ### Deliverables & Architecture Records
> - **Commit**: [`6c8781c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`6c8781c`) — *feat(cli): restructure commands under device, add static build, bubble tea UX, and pkcs11 parity*
> - **ADR Formalized**: [[Architecture/Decisions/ADR-0015 - HSM CLI Restructuring, Static Compilation, Bubble Tea UX, and PKCS11 Equivalence|ADR-0015: HSM CLI Restructuring, Static Compilation, Bubble Tea UX, and PKCS#11 Equivalence]]
> - **Technical Specification**: [[Specification/HSM CLI Restructuring, Static Compilation, Bubble Tea UX, and PKCS11 Equivalence|Technical Specification: HSM CLI Restructuring, Static Compilation, Bubble Tea UX & PKCS#11 Equivalence]]
> - **Feature Note**: [[features/cli-restructuring-bubbletea-pkcs11|HSM CLI Restructuring, Static Compilation, Bubble Tea UX & PKCS#11 Equivalence]]
> - **Implementation Plan**: [[Plan/HSM CLI Restructuring, Static Compilation, Bubble Tea UX, and PKCS11 Equivalence Implementation Plan|Implementation Plan: HSM CLI Restructuring, Static Compilation, Bubble Tea UX & PKCS#11 Equivalence]]
> - **CLI Reference**: [[Development/CLI Reference|CLI Reference (hsmutil)]]
> - **Status Note**: [[git-status|Workspace Git Status & Repository Topologies]]

---

## [Merged] — 2026-11-05: Documentation Terminology Generalization to Generic HSM USB Key (Merged into main)

> [!NOTE]
> **Post-Merge Milestone**: Documentation terminology generalization successfully merged into `main` across all 6 repositories. Feature branch `task/generalize-doc-terminology` merged and local task branches pruned across all repositories. All titles and high-level prose standardized on generic **Hardware Security Module (HSM)** and **HSM USB Key / Dongle** terminology per [[Architecture/Decisions/ADR-0014 - Documentation Terminology Generalization to Generic HSM USB Key|ADR-0014]], while explicitly preserving firmware target hardware scoping in [`hsm-ncs-firmware`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) (Nordic Semiconductor nRF52840 USB Dongle `PCA10059`) and non-breaking machine-readable identifiers (`libnrf52840_pkcs11.*`, `NRF52840_HSM_*`, `nrf52840-hsm-kmod`).
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merge Details Across All 6 Repositories**:
> - **Status**: Merged
> - **Source Branch**: `task/generalize-doc-terminology` (pruned)
> - **Target Branch**: `main`
> - **Working Trees**: Clean across all 6 repositories
>
> **Delivered Commits**:
> 1. **Root Workspace ([`nrf52840-hsm`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm))**: Commit [`af2d24e`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (`af2d24e`) — Generalized root [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/README.md) and [`AGENTS.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/AGENTS.md).
> 2. **Microcontroller Firmware ([`hsm-ncs-firmware`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware))**: Commit [`e03c9bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) (`e03c9bb`) — Updated [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware/README.md) with explicit scope note that firmware currently exclusively supports the nRF52840 USB Dongle (`PCA10059`).
> 3. **Host CLI & TUI ([`hsm-cli`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli))**: Commit [`189c7fd`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (`189c7fd`) — Generalized [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli/README.md) to `hsm-cli (hsmutil)` for interacting with HSM USB key, retained environment variables.
> 4. **PKCS#11 Provider ([`hsm-libpkcs11`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-libpkcs11))**: Commit [`9c54759`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-libpkcs11) (`9c54759`) — Generalized [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-libpkcs11/README.md) description, retained library names and environment variables.
> 5. **Air-Gapped OS ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi))**: Commit [`28925aa`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (`28925aa`) — Generalized [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/README.md) to HSM USB key and appliance, retained driver name `nrf52840-hsm-kmod`.
> 6. **Central Knowledge Vault ([`hsm-obsidian`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian))**: Commits [`682fbfc`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) (`682fbfc`), [`f1d5a7c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) (`f1d5a7c`), and [`e91555a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) (`e91555a`) — Authored [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian/README.md), generalized [`00 - Index.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian/00%20-%20Index.md), updated [`Architecture/System Architecture.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian/Architecture/System%20Architecture.md), recorded [[Architecture/Decisions/ADR-0014 - Documentation Terminology Generalization to Generic HSM USB Key|ADR-0014]], [[Plan/Documentation Terminology Generalization Implementation Plan|Implementation Plan]], [[features/documentation-terminology-generalization|Feature Specification]], and updated post-merge release tracking records.
>
> ### Deliverables & Architecture Records
> - **Commits**: [`af2d24e`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) (Root), [`e03c9bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) (Firmware), [`189c7fd`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) (CLI), [`9c54759`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-libpkcs11) (PKCS#11), [`28925aa`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) (Air-Gapped OS), [`e91555a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-obsidian) (Knowledge Vault)
> - **ADR Formalized**: [[Architecture/Decisions/ADR-0014 - Documentation Terminology Generalization to Generic HSM USB Key|ADR-0014: Documentation Terminology Generalization to Generic HSM USB Key]]
> - **Feature Specification**: [[features/documentation-terminology-generalization|Documentation Terminology Generalization]]
> - **Implementation Plan**: [[Plan/Documentation Terminology Generalization Implementation Plan|Documentation Terminology Generalization Implementation Plan]]
> - **Status Note**: [[git-status|Workspace Git Status & Repository Topologies]]

---

## [Merged] — 2026-11-05: Fix macOS CDC-ACM Enumeration for Interface 2 (Merged into feature/at-dfu-support)

> [!NOTE]
> **Post-Merge Milestone**: Feature branch `bugfix/macos-cdc-acm-enumeration` successfully fast-forward merged into `feature/at-dfu-support` (`7aa1d2b..1d76b0d`) in `nrf52840-hsm-firmware`. Working tree clean, HEAD at [`1d76b0d`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware). Resolves macOS USB CDC-ACM enumeration failure on Interface 2 (`cdc_acm_uart1`) per [[Architecture/Decisions/ADR-0013 - Standard CDC-ACM AT Protocol Descriptors for macOS Dual Enumeration|ADR-0013]].
>
> **Lifecycle Phase**: Phase 6 Post-Merge Complete.
>
> **Merge Details**:
> - Repository: [`nrf52840-hsm-firmware`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware)
> - Source Branch: `bugfix/macos-cdc-acm-enumeration`
> - Target Branch: `feature/at-dfu-support`
> - Status: Fast-forward merged (`7aa1d2b..1d76b0d`)
> - Current Branch: `feature/at-dfu-support`
> - Working Tree: Clean
> - HEAD: [`1d76b0d`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware)
>
> **Merged Commits**:
> - [`0e7361b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) (`0e7361b269f56090f981bfbd786a9bdd92a6e00e`): *fix(usb): standard CDC-ACM AT protocol descriptors for macOS dual enumeration (ADR-0013)*
> - [`1d76b0d`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) (`1d76b0db6ff676b763ecaa82a20ca8817343468d`): *docs(firmware): update README with CDC-ACM AT protocol descriptor standardization (ADR-0013)*
>
> **Files Changed**:
> - [`firmware/app/src/usb_serial.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/firmware/app/src/usb_serial.c): Standardized Interface 2 descriptor `bInterfaceProtocol` and IAD `bFunctionProtocol` to `0x01` (ITU-T V.250 AT command protocol), restoring simultaneous `/dev/cu.usbmodemF7820A1E3B161` (Console) and `/dev/cu.usbmodemF7820A1E3B163` (HSM AT channel).
> - [`firmware/app/src/dfu_service.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/firmware/app/src/dfu_service.c): Padded chunk writes to 4-byte flash write word boundary (with `0xFF`) satisfying internal flash controller alignment.
> - [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware/README.md): Documented protocol descriptor standardization.
>
> **Physical Hardware Verification**:
> - Validated on primary PCA10059 dongle (`F7:82:0A:1E:3B:16`) via Segger J-Link probe `802007333`.
> - Validated on secondary PCA10059 dongle (`D7:4B:8A:9C:AB:28`, UID `EB53D74B8A9CAB28`) via J-Link probe `802007333`: full SWD flash (`merged.hex`), dual CDC-ACM enumeration (`/dev/cu.usbmodemD74B8A9CAB281` and `/dev/cu.usbmodemD74B8A9CAB283`), PIN authentication (`123456`), AT DFU chunk streaming upgrade (142,331 bytes) with MCUboot test swap and self-confirmation, and factory reset (`hsmutil reset -y`). 100% Passed.
> - Simultaneous console and HSM AT channel generated across both hardware units without host kernel errors.
> - Verified with `hsmutil --port /dev/cu.usbmodemD74B8A9CAB283 info`, `auth`, `firmware update`, and `reset`. 100% Passed.

### Deliverables & Architecture Records
- **Commits**: [`0e7361b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware), [`1d76b0d`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware)
- **ADR Formalized**: [[Architecture/Decisions/ADR-0013 - Standard CDC-ACM AT Protocol Descriptors for macOS Dual Enumeration|ADR-0013: Standard CDC-ACM AT Protocol Descriptors for macOS Dual Enumeration]]
- **Updated ADR**: [[Architecture/Decisions/ADR-0002 - In-Tree Protocol Descriptor Patching vs macOS DriverKit Extension|ADR-0002]] (updated with note referencing ADR-0013)
- **Feature Specification**: [[features/fix-macos-cdc-acm-enumeration|Fix macOS CDC-ACM Enumeration for Interface 2]]
- **Technical Specification**: [[Specification/Fix macOS CDC-ACM Enumeration for Interface 2|Fix macOS CDC-ACM Enumeration for Interface 2]]
- **Implementation Plan**: [[Plan/Fix macOS CDC-ACM Enumeration for Interface 2 Implementation Plan|Fix macOS CDC-ACM Enumeration for Interface 2 Implementation Plan]]
- **Architecture Record**: [[Architecture/USB Composite Stack|USB Composite Stack Architecture]] (updated Interface 2 protocol allocation and macOS driver matching criteria)
- **Telemetry Records**:
  - [[Monitoring/2026-11-05 - Production Flashing, DFU Verification, and Factory Reset - Second Dongle|Telemetry: Production Flashing, DFU Verification, and Factory Reset - Second Dongle]]
  - [[Monitoring/2026-11-05 - Production Flashing and USB CDC-ACM Interface Anomaly|Telemetry: Production Flashing and USB CDC-ACM Interface Anomaly]]

---

## [v0.5.0-alpha] — 2026-11-05: Yocto 6.1 (Blacksail) Upgrade, Boot Visibility, U-Boot Hardening & Password Policy

> [!NOTE]
> **Release Highlights**: Major platform upgrade of `rpi-z2w-yocto-hsm` to **Yocto Project 6.1 (`blacksail`, BitBake 2.20)** with **Linux Kernel 6.12+**. Implements kernel boot console multiplexing (dual HDMI/UART broadcast in development vs. silent console in production), hardened non-interactive U-Boot (`CONFIG_BOOTDELAY=-2`, `silent=1`, null console), default operator account password initialized to `password`, system-wide PAM `pam_pwquality` password complexity enforcement (10+ chars, mixed case, digits, symbols, no repetitions, no sequences), and 90-day password expiration policy (`PASS_MAX_DAYS 90`).
>
> **Release Status**: **Merged & Released (Phase 6 Post-Merge Complete)**. Fast-forward merged branch `task/upgrade-yocto-6.1-blacksail` into `main` at head commit [`aee860a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) (`aee860a39385cb71554f2243e94621a843d411b4`). Cumulative diff across 7 commits: **42 files changed, 767 insertions(+), 83 deletions(-)**.
>
> **Verification Status**: **100% Passed** across all quality gates:
> - All acceptance criteria AC-1 through AC-6 verified and satisfied.
> - Password validator suite ([`scripts/test-password-validator.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/scripts/test-password-validator.sh)): **14/14 tests passed** (4 valid passwords accepted, 10 invalid passwords properly rejected).
> - Security configuration verifier ([`scripts/verify-security-configs.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/scripts/verify-security-configs.sh)): **19/19 checks passed** (zero errors across YAML kas configs, bbappends, Kconfigs, PAM rules, and shadow settings).
> - BitBake recipe syntax: **0 parse errors** across all recipes.

### 1. Summary of Changes

| Subsystem | Branch | Commit | Key Additions |
| :--- | :--- | :--- | :--- |
| **Air-Gapped OS** (`rpi-z2w-yocto-hsm`) | `main` | [`aee860a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) | Synchronized README directory layout, automated verification test suites, and ADR cross-references. |
| **Air-Gapped OS** (`rpi-z2w-yocto-hsm`) | `main` | [`5155f4c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) | Implemented boot log visibility specialization (`rpi-cmdline.bbappend`), hardened silent U-Boot (`silent-boot.cfg`, `squashfs.cfg`), default password `password`, PAM `pam_pwquality` complexity, 90-day password expiration (`PASS_MAX_DAYS 90`), `first-login-wizard.sh` pre-validator, and test suites (`test-password-validator.sh`, `verify-security-configs.sh`). |
| **Air-Gapped OS** (`rpi-z2w-yocto-hsm`) | `main` | [`3634d7a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) | Updated documentation and Makefile for Yocto 6.1 Blacksail. |
| **Air-Gapped OS** (`rpi-z2w-yocto-hsm`) | `main` | [`7d52c9b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) | Linux 6.12+ `.llseek = noop_llseek` version guard in `nrf52840_hsm.c`. |
| **Air-Gapped OS** (`rpi-z2w-yocto-hsm`) | `main` | [`fc8259a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) | Migrated recipes to `${UNPACKDIR}`; dropped legacy `debug-tweaks` in favor of `allow-root-login post-install-logging`. |
| **Air-Gapped OS** (`rpi-z2w-yocto-hsm`) | `main` | [`d15e5c5`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) | Internalized Raspberry Pi RAUC A/B integration into `meta-hsm-os`; dropped `meta-rauc-community` and `meta-lts-mixins`; layer compat `blacksail`. |
| **Air-Gapped OS** (`rpi-z2w-yocto-hsm`) | `main` | [`515ff0c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) | Decomposed monolithic `poky` into `openembedded-core`, `bitbake` (2.20), and `meta-yocto` in `kas-project.yml`. |
| **Obsidian Vault** (`nrf52840-hsm-obsidian`) | `master` | Current | Synchronized `Architecture/07 - Air-Gapped RPi HSM OS Architecture.md`, `Development/Yocto Build and RAUC Update Guide.md`, `features/yocto-boot-visibility-and-password-policy.md`, `00 - Index.md`, `git-status.md`, and indexed ADRs (ADR-0007 through ADR-0012). |

---

### 2. Detailed Subsystem Changes

#### Boot Visibility & Console Specialization (ADR-0010)
- Created `recipes-bsp/bootfiles/rpi-cmdline.bbappend` specializing `CMDLINE` based on `HSM_DEV_MODE`:
  - **Development (`HSM_DEV_MODE="1"`)**: `CMDLINE_DEV = "console=serial0,115200 console=tty1 loglevel=7 debug earlyprintk"`. Kernel `printk` broadcasts to both the physical HDMI display (`tty1`) and UART serial console (`serial0`), while attaching `/dev/console` to the foreground display.
  - **Production (`HSM_DEV_MODE="0"`)**: `CMDLINE_PROD = "quiet loglevel=0 console=tty1 fsck.mode=skip"`. Suppresses serial UART output entirely and silences HDMI boot logs.
- Cleaned up obsolete BitBake `APPEND` references from `kas-dev.yml` and `kas-prod.yml`.

#### Hardened Non-Interactive U-Boot Bootloader (ADR-0011)
- Replaced fragile board-specific `rpi_arm64_defconfig.patch` with modular Kconfig fragments:
  - [`squashfs.cfg`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-bsp/u-boot/files/squashfs.cfg): enables `CONFIG_FS_SQUASHFS=y` and `CONFIG_CMD_SQUASHFS=y`.
  - [`silent-boot.cfg`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-bsp/u-boot/files/silent-boot.cfg): enables `CONFIG_BOOTDELAY=-2`, `CONFIG_SILENT_CONSOLE=y`, `CONFIG_SYS_DEVICE_NULLDEV=y`, and `CONFIG_SILENT_U_BOOT_ONLY=y`.
- Updated `rpi-u-boot-scr.bbappend` and `boot.cmd.in`: in production mode, injects `setenv silent 1` and comments out RAUC slot diagnostic `echo` statements, eliminating boot banners and abort countdowns.

#### Operator Identity, PAM Complexity & Password Expiration (ADR-0012)
- Reconfigured default operator password in `hsmutil-user.bb` to `password` (SHA-512 crypt hash `$6$saltsalt$qFmFH.bQmmtXzyBY0s9v7Oicd2z4XSIecDzlB5KiA2/jctKu9YterLp8wwnSq.qc.eoxqOmSuNp2xS0ktL3nh/`).
- Added system-wide PAM `pam_pwquality` enforcement via `recipes-extended/libpwquality/`:
  - Enforces: minimum 10 characters, at least 1 digit, 1 uppercase, 1 symbol, no 2 consecutive identical characters (`maxrepeat=1`), no 3 sequential characters (`maxsequence=2`), and strict root enforcement (`enforce_for_root`).
- Enforced 90-day password expiration policy (`PASS_MAX_DAYS 90`) via `recipes-extended/shadow/shadow_%.bbappend` and `shadow-sysroot_%.bbappend` in both target and sysroot `/etc/login.defs`.
- Enhanced `first-login-wizard.sh` with interactive pre-validation and actionable feedback for each complexity rule violation.

#### Automated Test & Verification Suites
- `scripts/test-password-validator.sh`: 14 comprehensive test cases verifying positive acceptance and rejection of short, low-complexity, repeating, and sequential candidate passwords.
- `scripts/verify-security-configs.sh`: 19 automated assertions inspecting YAML kas configurations, bbappend recipes, Kconfig fragments, shadow parameters, and PAM rule files.

---

## [v0.4.0-alpha] — 2026-11-05: Air-Gapped Raspberry Pi Embedded Linux OS (`rpi-z2w-yocto-hsm`)

> [!NOTE]
> **Release Highlights**: Addition and initialization of the `rpi-z2w-yocto-hsm` sub-repository delivering an ultra-hardened, air-gapped 64-bit embedded Linux operating system built with Yocto Project 5.0 LTS (`scarthgap`) and Linux Kernel 6.6 LTS. Features containerized Kas build workflows, complete physical network elimination (WiFi, BLE, Ethernet disabled at hardware/DTB and kernel level), `nftables` 100% total-drop firewall, out-of-tree `nrf52840-hsm-kmod` kernel driver, mandatory first-login wizard with clock prompt, read-only root filesystem, USB mass storage automount, and dual-slot RAUC A/B update verification using x509 PKI certificates.
>
> **Release Status**: Scaffolding complete; development OS image (`hsm-image-dev`) verified with 5,844 BitBake tasks successfully completed; uncompressed `.img` (`1.6 GB`, via `IMAGE_TYPEDEP:img = "wic"` and `IMAGE_CMD:img`), compressed `.wic.bz2` (`168 MB`), fast block map `.wic.bmap` (`8.0 KB`), and `.tar.bz2` (`73 MB`) deployed; cross-platform macOS/Linux SD card flashing (`scripts/flash-sd.sh`) aligned; root Makefile targets integrated; architecture documentation indexed in vault.

### 0. Milestone: Verified Yocto Development Build (5,844 Tasks Succeeded)

- **Target Image**: `hsm-image-dev` for `raspberrypi0-2w-64` (Raspberry Pi Zero 2 W 64-bit).
- **Build Execution**: Successfully executed `kas build kas-dev.yml` (via `make yocto-build-dev`): **5,844 tasks attempted and succeeded** with zero errors or task failures.
- **Deployed Artifacts** in [`rpi-z2w-yocto-hsm/build/deploy/images/raspberrypi0-2w-64/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/build/deploy/images/raspberrypi0-2w-64):
  - `hsm-image-dev-raspberrypi0-2w-64.rootfs.img` (**1.6 GB**, symlink to `hsm-image-dev-raspberrypi0-2w-64.rootfs-20261105103859.img`): Uncompressed raw bootable SD disk image with dual-slot A/B partitions and U-Boot (`IMAGE_FSTYPES = "tar.bz2 img wic.bz2 wic.bmap"`).
  - `hsm-image-dev-raspberrypi0-2w-64.rootfs.wic.bz2` (**168 MB**): Bzip2-compressed raw bootable SD disk image with dual-slot A/B partitions and U-Boot.
  - `hsm-image-dev-raspberrypi0-2w-64.rootfs.wic.bmap` (**8.0 KB**): Block map file for accelerated flashing.
  - `hsm-image-dev-raspberrypi0-2w-64.rootfs.tar.bz2` (**73 MB**): Rootfs compressed tarball containing packages and `hsmutil`.
  - Kernel Device Tree Overlays & Boot Files: `disable-bt.dtbo` (1.0 KB), `disable-wifi.dtbo` (387 B), `dwc2.dtbo` (801 B), `bcm2710-rpi-zero-2.dtb` (33.7 KB), `boot.scr` (1.3 KB).
- **Flashing Procedures**:
  - Direct raw flasher: `./scripts/flash-sd.sh build/deploy/images/raspberrypi0-2w-64/hsm-image-dev-raspberrypi0-2w-64.rootfs.img <target_device>`.
  - Direct streaming flasher: `./scripts/flash-sd.sh build/deploy/images/raspberrypi0-2w-64/hsm-image-dev-raspberrypi0-2w-64.rootfs.wic.bz2 <target_device>`.
  - Fast block map copy: `sudo bmaptool copy --bmap build/deploy/images/raspberrypi0-2w-64/hsm-image-dev-raspberrypi0-2w-64.rootfs.wic.bmap build/deploy/images/raspberrypi0-2w-64/hsm-image-dev-raspberrypi0-2w-64.rootfs.img <target_device>`.

### 1. Summary of Changes

| Subsystem | Branch | Commit | Key Additions |
| :--- | :--- | :--- | :--- |
| **Air-Gapped OS** (`rpi-z2w-yocto-hsm`) | `main` | [`f4adf0b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm) | Custom `img` image type (`IMAGE_TYPEDEP:img = "wic"`, `IMAGE_CMD:img`) outputting uncompressed `.img` (`IMAGE_FSTYPES = "tar.bz2 img wic.bz2 wic.bmap"`) with zero stale `.wic` files; aligned `scripts/flash-sd.sh`, `.gitignore`, and `README.md`. Previous: Uncompressed `.wic` & Darwin/Linux `dd` flags (`b99899f`), U-Boot device tree handoff (`91428c8`), packaging conflicts (`053bf75`, `cb4e8ca`), Yocto 5.0 layer (`1ce95a1`). |
| **Workspace Root** (`nrf52840-hsm`) | `master` | [`3713c98`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) | Added `rpi-z2w-yocto-hsm` to `SUBREPOS` in root `Makefile`; added `yocto-build-dev`, `yocto-build-prod`, `yocto-bundle`, `yocto-shell`, and `yocto-clean` targets; updated root `AGENTS.md`. |
| **Obsidian Vault** (`nrf52840-hsm-obsidian`) | `master` | [`edf62cd`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-obsidian) | Authored `Architecture/07 - Air-Gapped RPi HSM OS Architecture.md`, `Hardware/Waveshare USB HAT (B) Integration.md`, `Development/Yocto Build and RAUC Update Guide.md`, `features/uncompressed-wic-image-and-sd-flash-tooling.md`, updated `00 - Index.md`, `git-status.md`, and `Changelog.md`. |

---

### 2. Detailed Subsystem Changes

#### Air-Gapped OS Subsystem (`rpi-z2w-yocto-hsm`)
- **Yocto Layer & Architecture**:
  - Initialized custom layer `meta-hsm-os` compatible with Yocto 5.0 (`scarthgap`).
  - Integrated `kas` orchestration with reproducible container runtime (`ghcr.io/siemens/kas/kas:latest`).
  - Configured `hsm-image-base.bb` with `read-only-rootfs` and common utilities.
  - Implemented `hsm-image-prod.bb` with locked root superuser (`usermod -L root`) and `hsm-image-dev.bb` with root password `root`, sudo escalation, and debugging packages.
- **Kernel & Hardware Lockdown**:
  - Implemented kernel config fragment (`hardened.cfg`) stripping wireless (`CONFIG_CFG80211=n`, `CONFIG_BT=n`), Ethernet, USB net drivers, and user GPIO probing (`CONFIG_GPIO_SYSFS=n`).
  - Enforced kernel memory hardening: `CONFIG_SECURITY=y`, `CONFIG_HARDENED_USERCOPY=y`, `CONFIG_FORTIFY_SOURCE=y`, `CONFIG_STRICT_KERNEL_RWX=y`, `CONFIG_RANDOMIZE_BASE=y`.
  - Configured `/boot/config.txt` via `rpi-config_%.bbappend`: disabled WiFi/Bluetooth (`disable-wifi`, `disable-bt`), forced DWC2 host mode (`dtoverlay=dwc2,dr_mode=host`) for Waveshare USB HAT (B), and enabled HDMI console force hotplug (`hdmi_force_hotplug=1`, `hdmi_drive=2`).
- **Out-of-Tree Driver (`nrf52840-hsm-kmod`)**:
  - Dedicated character driver matching USB `0x1209:0x0001` and extracting device BLE address from USB serial number.
  - Blacklisted generic Linux ACM driver (`blacklist-cdc-acm.conf`) for exclusive dongle claiming.
  - In production mode: binds and exposes AT command channel (`cdc_acm_uart1`) under `/dev/tty.hsm<ble><num>` with symlink `/dev/tty.hsm` while suppressing logger port (`cdc_acm_uart0`).
  - In development mode: exposes both console and AT command ports.
  - Installed udev rules (`99-nrf52840-hsm.rules`) setting permissions to `0660` with group `dialout`.
- **Volatile Storage & Logging**:
  - Implemented `volatile-storage` service and `hsm-setup-volatile.sh`:
    - Mounts `tmpfs` on `/media` for unprivileged USB storage mount points.
    - Mounts `overlayfs` on `/etc` (`/run/overlay/etc-upper`), allowing runtime password updates in volatile RAM without altering immutable flash.
    - Mounts `tmpfs` on `/home/hsmutil` populated from `/etc/skel`.
  - Implemented `systemd-journald-airgap`:
    - Production: `Storage=none`, zero console/syslog/kmsg forwarding (no disk or console data leakage).
    - Development: `Storage=volatile` with 64 MB RAM buffer limit.
- **Network Security & User Space**:
  - Enforced `nftables` default drop across input, output, and forward chains.
  - Configured dedicated unprivileged user `hsmutil` in groups `users`, `dialout`, `tty`, `storage` with SHA-512 crypt password.
  - Implemented mandatory first-login wizard (`first-login-wizard.sh`) enforcing user password change, physical keyboard layout selection (`loadkeys`), and UTC timezone standard.
  - Implemented every-login UTC clock synchronization prompt (`clock-setup.sh`) backed by setuid root C helper (`hsm-set-date`), allowing unprivileged time synchronization without sudo.
  - Implemented USB storage automount service under `/media/usb-*` for `hsmutil` user space key exports and backups.
- **Dual-Slot RAUC A/B Updates**:
  - Integrated `meta-rauc` and `meta-rauc-raspberrypi` with U-Boot boot counter and watchdog fallback.
  - Implemented ECDSA P-256 PKI key generation script (`generate-rauc-keys.sh`) and offline bundle generator (`create-rauc-bundle.sh`).
  - Automated USB update installer service (`rauc-usb-autoinstall`): detects `*.raucb` bundles on USB insertion via `usb-mount.sh` and verifies x509 CMS signatures before streaming into the inactive slot.

---

### 3. Investigation & Remediation: First-Boot Device Tree Failure (`91428c8`)

- **Root Cause Assessment**: [[investigations/01 - RPi Zero 2 W First Boot Device Tree Failure|01 - RPi Zero 2 W First Boot Device Tree Failure]] (Session `7727fe1d-b544-42ae-848b-ab6b2767f731`).
- **Defects Remediated**:
  1. **Device Tree Handoff (`boot.cmd.in`)**: Eliminated erroneous `load mmc 0:1 ${fdt_addr_r} booti.dtb` which halted with error `-14`. Passed firmware-prepared device tree pointer at `${fdt_addr}` directly to `booti ${kernel_addr_r} - ${fdt_addr}`, preserving VideoCore hardware overlays (`disable-bt`, `disable-wifi`, `dwc2`).
  2. **VideoCore Bootargs Extraction**: Added `fdt addr ${fdt_addr} && fdt get value bootargs /chosen bootargs` to initialize serial console and kernel parameters from `cmdline.txt`.
  3. **Dual-Slot Kernel Isolation**: Updated RAUC boot logic to load `/boot/Image` directly from the active slot (`mmc 0:2` for Slot A, `mmc 0:3` for Slot B) with fallback to `mmc 0:1`, ensuring atomic kernel updates and rollbacks.
  4. **Dual-Slot WIC Partitioning**: Set `WKS_FILE = "sdimage-dual-raspberrypi.wks.in"` in `kas-project.yml` ensuring Partition 1 (`boot`), Partition 2 (`rootfs_A`), and Partition 3 (`rootfs_B`) are provisioned in `.wic` images.

---

## [v0.3.0] — 2026-10-31: Factory Reset Safeguards & Multi-Device Auto-Discovery Disambiguation

> [!NOTE]
> **Release Highlights**: Implementation of irreversible hardware factory reset zeroization (`keystore_factory_reset`) on CryptoCell CC310 keys (slots 1..32) and Shamir master secret in NVS, interactive confirmation prompt and `-y`/`--yes` bypass in `hsmutil reset`, and strict auto-discovery disambiguation (`ErrMultipleDevicesDetected`) preventing accidental targeting of multiple connected HSM dongles.
>
> **Release Status**: Merged via fast-forward into `master` / `main` production branches across all repositories with feature branches pruned. Verified with 100% test pass rate across unit tests, production sysbuilds, and root integration test suites.

### 1. Summary of Changes

| Subsystem | Merged Branch | Target Branch | Commit | Key Additions |
| :--- | :--- | :--- | :--- | :--- |
| **Firmware** (`nrf52840-hsm-firmware`) | `feature/factory-reset-zeroization` (pruned) | `main` | [`ae087c1`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) | `keystore_factory_reset()` wiping CC310 slots 1..32, SSS zeroization, factory defaults restore, NVS persistence, `AT+RESET` & `AT+FACTORYRESET` (Base commit: [`166c307`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware)). |
| **CLI** (`nrf52840-hsm-cli`) | `feature/reset-safeguard-and-disambiguation` (pruned) | `main` | [`c110845`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli) | Interactive reset safeguard prompt `[y/N]`, `-y/--yes` bypass, `ErrMultipleDevicesDetected` disambiguation error, `ResolvePortOrSerial()` (Base commit: [`29659c2`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-cli)). |
| **Workspace Root** (`nrf52840-hsm`) | `feature/reset-and-disambiguation-tests` (pruned) | `master` | [`61a400e`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) | Mock PTY factory zeroization, AT client cryptographic reset test assertions, end-to-end integration test coverage (Base commit: [`c4fb7d6`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm)). |
| **Obsidian Vault** (`nrf52840-hsm-obsidian`) | `master` | `master` | [`6ad1077`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-obsidian) | ADR-0004, feature specification, implementation plan, pre-merge & post-merge release records. |

---

### 2. Detailed Subsystem Changes

#### Firmware Subsystem (`nrf52840-hsm-firmware`)
- **Factory Reset Hardware Zeroization**:
  - Implemented `keystore_factory_reset(void)` in `firmware/lib/src/keystore.c` and header prototype in `include/hsm/keystore.h`.
  - Iterates all 32 persistent slots and calls `crypto_cc310_destroy_key(slot_id)`.
  - Zeroizes RAM Shamir Secret Sharing master secret with `sss_zeroize()`.
  - Restores default master PIN (`"12345678"`) and resets PIN retry counter to `3`.
  - Persists zeroized state to Non-Volatile Storage (`save_to_nvs()`).
  - Emits asynchronous state notification `notify_state(HSM_STATE_UNCONFIGURED)` switching RGB LED to breathing BLUE.
- **AT Command Handler**:
  - Bound `AT+RESET` and added alias `AT+FACTORYRESET` to `keystore_factory_reset()`.

#### Host CLI Subsystem (`nrf52840-hsm-cli`)
- **Confirmation Safeguards (`hsmutil reset`)**:
  - Bound `-y, --yes` flag to bypass interactive prompt.
  - Interactive warning banner and explicit `(yes/no)` confirmation prompt on stdin.
  - Non-affirmative responses abort cleanly with exit code 0 and `Reset cancelled.`.
  - Success feedback informs operator that device is unconfigured and guides to `hsmutil init --threshold`.
- **Multi-Device Auto-Discovery Disambiguation**:
  - Defined domain error `ErrMultipleDevicesDetected` formatting a table of attached devices with BLE serials, AT Data ports, and Console ports.
  - Refactored `AutoDiscoverPortTargeting()` to halt with `ErrMultipleDevicesDetected` if `len(dongles) > 1` and no `--serial` or `--port` is supplied.
  - Implemented `ResolvePortOrSerial()` transparently parsing paths vs 12-digit hex BLE serials for `hsmutil key migrate`.

#### Workspace Root & Test Harness (`scripts`)
- **Mock HSM Serial Engine**:
  - Enhanced `scripts/mock_hsm_pty.py` to clear all key slots, master secret, and revert `shamir_initialized` to `False` on `AT+RESET`.
- **Automated Integration & Regression Tests**:
  - Added cryptographic reset verification in `scripts/test_at_client.py`.
  - Added reset safeguard prompt cancellation and `--yes` assertions to `scripts/run_integration_tests.sh`.

---

### 3. Architecture Decision Records

- [[Architecture/Decisions/ADR-0004 - Factory Reset Semantics and Safeguards|ADR-0004: Factory Reset Semantics and Safe Erasure Safeguards]]
- [[Architecture/Decisions/ADR-0003 - Host Port Discovery and Serial Targeting Strategy|ADR-0003: Host Port Discovery and Serial Targeting Strategy]]

---

## [v0.2.0] — 2026-10-31: USB Descriptors & Device Identification

> [!NOTE]
> **Release Highlights**: Complete implementation of deterministic hardware BLE address serial numbers, runtime USB protocol descriptor patching, macOS dual CDC-ACM device node predictability (`suffix 1` for Console, `suffix 3` for AT data), CLI and PKCS#11 multi-device autodiscovery and `--serial` targeting.

### 1. Summary of Changes

| Subsystem | Merged Branch | Merge Commit | Key Additions |
| :--- | :--- | :--- | :--- |
| **Firmware** (`nrf52840-hsm-firmware`) | `feature/usb-descriptors-ble-address` $\rightarrow$ `main` | [`adb9c1e`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-firmware) | Dynamic FICR BLE serial number hook, runtime protocol patching (`0x0001`/`0x0002`), custom string descriptors. |
| **CLI** (`nrf52840-hsm-cli`) | `feature/usb-descriptors-ble-address` $\rightarrow$ `main` | [`c9f4590`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-cli) | Port autodiscovery heuristics (score suffix `3`), `hsmutil devices` (`list`) command, `--serial` (`-s`) flag, `NRF52840_HSM_SERIAL`. |
| **PKCS#11** (`nrf52840-hsm-libpkcs11`) | `feature/usb-descriptors-ble-address` $\rightarrow$ `main` | [`4673116`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-libpkcs11) | Port candidate scoring (`serial_score_candidate`), quicksort candidate prioritization, `NRF52840_HSM_SERIAL` support. |
| **Docs Vault** (`nrf52840-hsm-obsidian`) | `master` | [`c29b40a`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/nrf52840-hsm-obsidian) | Feature specification, implementation plan, ADR-0001, ADR-0002, ADR-0003, Phase 3-5 session logs. |
| **Workspace Root** (`nrf52840-hsm`) | `master` / `main` | [`4b6d55b`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) | Root README update with deterministic macOS port mappings, interface tables, and device targeting instructions. |

---

### 2. Detailed Subsystem Changes

#### Firmware (`nrf52840-hsm-firmware`)
- **Dynamic BLE Serial Number**:
  - Implemented `compute_ble_sn()` reading `NRF_FICR->DEVICEADDR[1]` (with BLE Random Static bitmask `0xC000`) and `NRF_FICR->DEVICEADDR[0]`.
  - Formatted 12-character uppercase hex serial (`%04X%08X`, MSB to LSB).
  - Strong symbol override of `usb_update_sn_string_descriptor()` returning dynamic BLE serial string.
  - Set `CONFIG_USB_DEVICE_SN="000000000000"` and enabled `CONFIG_HWINFO=y` in `prj.conf`.
- **Protocol Identifiers & String Descriptors**:
  - Registered user string descriptors via `USBD_STRING_DESCR_USER_DEFINE(primary)`:
    - `"Zephyr CDC ACM Console"`
    - `"nRF52840 HSM AT Interface"`
  - Implemented `usb_serial_patch_descriptors()` traversing `__usb_descriptor_start` prior to `usb_enable(NULL)`:
    - Interface 0 (Console CDC Comm): `bInterfaceProtocol = 0x01`, `iInterface = str_idx_console`.
    - Interface 2 (HSM AT CDC Comm): `bInterfaceProtocol = 0x02`, `iInterface = str_idx_hsm`.
- **Signed Binary Artifacts**:
  - MCUboot signed application: `firmware/app/build-prod/app/zephyr/zephyr.signed.bin`
  - Merged flash image: `firmware/app/build-prod/merged.hex`
  - DFU package: `firmware/app/build-prod/dfu_application.zip`

#### CLI (`nrf52840-hsm-cli`)
- **Port Autodiscovery Heuristics**:
  - Implemented candidate port scoring assigning suffix `3` score `+100` and demoting suffix `1` by `-50`.
  - Added `hsmutil devices` (alias `hsmutil list`) with optional `--json` flag to inspect connected dongles with BLE serial, Console port, and AT data port.
- **Serial Device Targeting**:
  - Added persistent `--serial` (`-s`) flag to target specific dongles by 12-digit hex BLE address or device UID.
  - Supported `NRF52840_HSM_SERIAL` environment variable.
- **Cross-Platform Compilation**:
  - Built binaries across 5 host targets: `darwin-arm64`, `linux-amd64`, `linux-arm64`, `windows-amd64.exe`, `windows-arm64.exe`.
  - Verified 100% Go unit test coverage (`go test ./...`).

#### PKCS#11 Library Provider (`nrf52840-hsm-libpkcs11`)
- **Candidate Port Scoring**:
  - Implemented `serial_score_candidate()`: assigns score `1000` to `tty.usbmodem*3`, `900` to `ttyACM*`, `800` to `ttyUSB*`, and `100` to `tty.usbmodem*1`.
  - Ordered candidates via `qsort` and `compare_port_candidates` before probing.
- **Direct Serial Targeting**:
  - Supports `NRF52840_HSM_SERIAL` environment variable for direct node synthesis `/dev/tty.usbmodem<SERIAL>3`.
- **Test Harness Verification**:
  - 100% CTest pass on `test_p11_mock` and hardware validation on physical dongles.

---

### 3. Verification & Validation Evidence

- **Dual-Device Isolation**: Tested simultaneously with two connected PCA10059 dongles:
  - Dongle 1: BLE `FD54E793A75540C9` $\rightarrow$ AT `/dev/tty.usbmodem31424103`, Console `/dev/tty.usbmodem31424101`
  - Dongle 2: BLE `3302311888499AC7` $\rightarrow$ AT `/dev/tty.usbmodem31424403`, Console `/dev/tty.usbmodem31424401`
- **Zero Crosstalk**: Targeted queries via `hsmutil info -s FD54E793A75540C9` and `hsmutil info -s 3302311888499AC7` confirmed complete channel separation.

---

### 4. Architecture Decision Records

- [[Architecture/Decisions/ADR-0001 - Hardware BLE Address for Deterministic USB Serial Number|ADR-0001: Hardware BLE Address for Deterministic USB Serial Number]]
- [[Architecture/Decisions/ADR-0002 - In-Tree Protocol Descriptor Patching vs macOS DriverKit Extension|ADR-0002: In-Tree Protocol Descriptor Patching vs macOS DriverKit Extension]]
- [[Architecture/Decisions/ADR-0003 - Host Port Discovery and Serial Targeting Strategy|ADR-0003: Host Port Discovery and Serial Targeting Strategy]]

---

## [v0.1.0] — 2026-10-29: Multi-Repository Genesis Architecture & Dual-Stage Secure Boot

> [!NOTE]
> **Genesis Release**: Initial multi-repository workspace initialization, dual-stage secure boot chain, dual CDC-ACM USB endpoints, cross-platform CLI, PKCS#11 shared library provider, and documentation vault.

### 1. Key Additions
- **Dual-Stage Secure Bootloader**: Stage 1 B0 immutable bootloader with CC310 hardware crypto validation $\rightarrow$ Stage 2 MCUboot with dual-slot partition manager $\rightarrow$ Signed Application using root ECDSA P-256 keys (`keys/root-ec-p256.pem`).
- **Dual CDC-ACM Endpoints**: Zephyr kernel logging and console on `cdc_acm_uart0`, HSM binary/AT commands on `cdc_acm_uart1`.
- **RGB LED State Engine**: Visual status indication for unconfigured (pulsing blue), locked (solid red), and unlocked (solid green) states.
- **`hsmutil` CLI / TUI**: Built with Go 1.24, Cobra, and BubbleTea for macOS, Linux, and Windows.
- **PKCS#11 Shared Library Provider**: Cryptoki v2.40 compliant shared library (`libnrf52840_pkcs11.dylib`/`.so`/`.dll`).
- **Root Automation**: Root `Makefile` coordinating `sync`, `status`, `firmware-build`, `firmware-flash`, `cli-build`, and `libpkcs11-build`.
- **Obsidian Documentation Vault**: Centralized vault in `nrf52840-hsm-obsidian/`.
