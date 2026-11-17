---
title: "Technical Specification: Fix BitBake do_update-bundle Task Failure During make yocto-bundle"
status: Approved
date: 2026-11-17
tags:
  - specification
  - architecture
  - yocto
  - kas
  - bitbake
  - rauc
  - ota
references:
  - "[[Architecture/Decisions/ADR-0035 - Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification|ADR-0035: Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification]]"
  - "[[Plan/Fix BitBake do_update-bundle Task Failure During make yocto-bundle Implementation Plan|Implementation Plan: Fix BitBake do_update-bundle Task Failure During make yocto-bundle]]"
  - "[[features/yocto-bundle-task-target|Feature Specification: Declarative Kas Bundle Target Configuration & Strict RAUC Packaging Verification]]"
  - "[[Development/Yocto Build and RAUC Update Guide|Operational Guide: Yocto Build and RAUC Update Guide]]"
  - "[[00 - Index|Vault Index]]"
---

# Technical Specification: Fix BitBake `do_update-bundle` Task Failure During `make yocto-bundle`

## 1. Executive Summary & Problem Motivation

### 1.1 Context
The Hardware Security Module (HSM) offgrid operating system [`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) is an air-gapped Yocto 6.1 (`blacksail`) Linux distribution targeting 64-bit Raspberry Pi hardware. System software updates are delivered over air-gapped media using RAUC (Robust Auto-Update Controller) via cryptographically signed dual-slot (A/B) `.raucb` update bundles.

Top-level orchestration in [`Makefile`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/Makefile) exposes `make yocto-bundle`, which delegates to `$(MAKE) -C hsm-yocto-offgrid-rpi bundle` and executes [`create-rauc-bundle.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/scripts/create-rauc-bundle.sh).

### 1.2 Problem Description
During execution of `make yocto-bundle`, BitBake aborts with a fatal recipe task resolution error:
```text
ERROR: Task do_update-bundle does not exist for target hsm-image-prod (/repo/build/../meta-hsm-os/recipes-core/images/hsm-image-prod.bb:do_update-bundle)
ERROR: Command execution failed: 1
Command "/repo/build/repos/bitbake/bin/bitbake -c update-bundle hsm-image-prod" failed with error 1
```

Furthermore, [`create-rauc-bundle.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/scripts/create-rauc-bundle.sh) swallows the BitBake exit code via an unhandled fallback `|| { ... }` block:
```bash
"${SCRIPT_DIR}/run-kas.sh" build kas-prod.yml -c update-bundle || {
    echo "Notice: Native RAUC host bundling fallback can be executed if rauc is installed locally."
    if command -v rauc >/dev/null 2>&1; then
        ...
    fi
}
echo "==> Update bundle packaging process complete."
```
When `rauc` is not installed on the developer host machine (typical case on macOS or non-embedded host Linux), the fallback block evaluates to a no-op, exiting with status `0` and printing that bundle packaging was completed despite no `.raucb` bundle having been built.

### 1.3 Root Cause Analysis
1. **Task vs. Target Misconception in Kas Arguments**:
   - In Kas CLI syntax, `-c, --cmd, --task <TASK>` specifies the BitBake task name (mapped to `do_<task>`).
   - The `--target <TARGET>` flag specifies the BitBake recipe to build.
   - When `create-rauc-bundle.sh` runs `run-kas.sh build kas-prod.yml -c update-bundle`, Kas uses the default target configured in `kas-prod.yml` (`hsm-image-prod`) and assigns `update-bundle` as the task name.
   - BitBake attempts to invoke `do_update-bundle` on `hsm-image-prod.bb`. Because `hsm-image-prod.bb` is an image recipe, it defines tasks like `do_image`, `do_rootfs`, and `do_build`, but has no `do_update-bundle` task.
2. **Bundle Architecture**:
   - In `meta-hsm-os/recipes-rauc/bundles/update-bundle.bb`, `update-bundle` is a standalone BitBake recipe inheriting `meta-rauc`'s `bundle.bbclass`:
     ```bitbake
     inherit bundle
     RAUC_BUNDLE_SLOTS = "rootfs"
     RAUC_SLOT_rootfs = "hsm-image-prod"
     RAUC_SLOT_rootfs[type] = "image"
     ```
   - To build this recipe, BitBake must be targeted with `bitbake update-bundle` (task `build`), NOT `bitbake -c update-bundle hsm-image-prod`.

---

## 2. Scope & Affected Repositories

| Repository / Sub-Repository | File | Action | Description |
| :--- | :--- | :--- | :--- |
| `hsm-yocto-offgrid-rpi` | `kas-bundle.yml` | **Create** | Declarative Kas configuration for building RAUC update bundles. |
| `hsm-yocto-offgrid-rpi` | `scripts/create-rauc-bundle.sh` | **Modify** | Target `kas-bundle.yml`, eliminate broken fallback, add strict error handling and artifact verification. |
| `hsm-yocto-offgrid-rpi` | `Makefile` | **Review** | Verify target dependency graph (`bundle: check-docker keys`). |

---

## 3. Architecture & Execution Flow

```mermaid
sequenceDiagram
    autonumber
    actor Developer
    participant RootMake as Root Makefile
    participant SubMake as hsm-yocto-offgrid-rpi/Makefile
    participant Script as scripts/create-rauc-bundle.sh
    participant RunKas as scripts/run-kas.sh
    participant Container as Docker / Podman Kas Container
    participant BitBake as BitBake (in container)
    participant Deploy as build/deploy/images/${MACHINE}/

    Developer->>RootMake: make yocto-bundle
    RootMake->>SubMake: $(MAKE) -C hsm-yocto-offgrid-rpi bundle
    SubMake->>Script: ./scripts/create-rauc-bundle.sh
    Script->>Script: ./scripts/generate-rauc-keys.sh
    Script->>RunKas: run-kas.sh build kas-bundle.yml
    RunKas->>Container: exec container with kas build kas-bundle.yml
    Container->>BitBake: bitbake -c build update-bundle
    Note over BitBake: Resolves update-bundle.bb<br/>Builds hsm-image-prod dependency<br/>Signs and packages RAUC bundle
    BitBake->>Deploy: Emit update-bundle-${MACHINE}.raucb
    Container-->>RunKas: Exit 0
    RunKas-->>Script: Exit 0
    Script->>Script: Verify *.raucb existence in deploy dir
    alt Artifact present
        Script-->>SubMake: Output bundle path & size, exit 0
        SubMake-->>Developer: Build succeeded
    else Artifact missing
        Script-->>SubMake: Fatal error, exit 1
        SubMake-->>Developer: Build failed
    end
```

---

## 4. Functional Requirements

### 4.1 FR-1: Declarative Kas Bundle Specification (`kas-bundle.yml`)
- **Path**: [`kas-bundle.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/kas-bundle.yml)
- **Specification**:
  - Must conform to Kas configuration header version `14`.
  - Must include `kas-prod.yml` to automatically inherit:
    - Base layers and distribution configuration from [`kas-project.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/kas-project.yml).
    - Production hardening flags (`prod_hardening`: `EXTRA_IMAGE_FEATURES = ""`, `HSM_DEV_MODE = "0"`, `IMAGE_FEATURES += "read-only-rootfs"`).
    - RAUC key paths (`RAUC_KEYRING_FILE`, `RAUC_KEY_FILE`, `RAUC_CERT_FILE`).
  - Must declare the target explicitly as:
    ```yaml
    header:
      version: 14
      includes:
        - kas-prod.yml

    target: update-bundle
    ```

### 4.2 FR-2: Kas Target Invocation in `create-rauc-bundle.sh`
- **Path**: [`scripts/create-rauc-bundle.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/scripts/create-rauc-bundle.sh)
- **Specification**:
  - Replace the erroneous command invocation:
    ```bash
    # REMOVE:
    "${SCRIPT_DIR}/run-kas.sh" build kas-prod.yml -c update-bundle
    ```
    with:
    ```bash
    # USE:
    KAS_MACHINE="${MACHINE}" "${SCRIPT_DIR}/run-kas.sh" build kas-bundle.yml
    ```
  - Support the `MACHINE` environment variable (defaulting to `raspberrypi0-2w-64`) with seamless forwarding to Kas.

### 4.3 FR-3: Strict Error Guard & Output Verification
- **Path**: [`scripts/create-rauc-bundle.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/scripts/create-rauc-bundle.sh)
- **Specification**:
  - Remove the silent fallback `|| { ... }` block that was suppressing BitBake errors.
  - Fail immediately (`set -euo pipefail`) if `run-kas.sh` exits non-zero.
  - Identify the target deploy directory based on the resolved machine:
    `${REPO_DIR}/build/deploy/images/${MACHINE}`.
  - Search for generated RAUC bundle artifacts matching `*update-bundle*.raucb` or `*.raucb`.
  - If no `.raucb` bundle file exists after the build command completes:
    - Log an explicit error: `ERROR: No RAUC update bundle (.raucb) found in deploy directory <DEPLOY_DIR>`.
    - Exit with code `1`.
  - If one or more `.raucb` bundle files exist:
    - Display the bundle file path(s), byte size, and modification timestamp.
    - Optionally copy or symlink the active bundle to a canonical output directory `${REPO_DIR}/build/deploy/bundles/` for convenience.
    - Exit with code `0`.

---

## 5. Non-Functional Requirements

### 5.1 Determinism & Reproducibility
- The bundle build must produce identical cryptographic update manifests given the same rootfs input and development keys.
- The build container execution must not pollute the host file system or leave residual permissions issues on build directories.

### 5.2 Build Cache & Sstate Preservation
- Inheriting `kas-prod.yml` guarantees that `hsm-image-prod` outputs generated during previous image builds (`make yocto-build-prod`) are reused directly from `sstate-cache`, avoiding redundant re-compilation of the rootfs during bundle creation.

### 5.3 Safety & Air-Gap Integrity
- The bundle recipe verifies development x509 keys and certificates generated by `generate-rauc-keys.sh`.
- Bundles must never embed unverified private keys or uncommitted local overrides.

---

## 6. Edge Cases & Mitigations

| Edge Case | Risk | Mitigation |
| :--- | :--- | :--- |
| **Missing RAUC development keys** | BitBake fails with missing certificate error during `do_bundle`. | `scripts/create-rauc-bundle.sh` runs `generate-rauc-keys.sh` before invoking Kas. |
| **Non-default `MACHINE` target** (e.g. `raspberrypi4-64`) | Bundle placed in machine-specific subfolder; verification checks wrong path. | `create-rauc-bundle.sh` reads `${MACHINE:-${KAS_MACHINE:-raspberrypi0-2w-64}}` and verifies `${REPO_DIR}/build/deploy/images/${MACHINE}/`. |
| **Host without `rauc` CLI utility** | Previously, host fallback was invoked and silently did nothing. | BitBake runs containerized RAUC tooling inside the official Kas container. Host `rauc` is unnecessary and silent fallback is eliminated. |
| **Interrupted build or stale `.raucb`** | Script might verify an outdated `.raucb` from a prior run. | Before building, record timestamp or check if new artifact is generated after build initiation. |

---

## 7. Verifiable Acceptance Criteria

1. **Kas Configuration Parsing**:
   - `kas-bundle.yml` is syntactically valid YAML.
   - When parsed by Kas, `cfg.get_bitbake_targets()` evaluates strictly to `['update-bundle']` and `cfg.get_bitbake_task()` evaluates to `'build'`.
2. **BitBake Task Resolution**:
   - Running `kas shell kas-bundle.yml -c "bitbake -p update-bundle"` resolves recipe `meta-hsm-os/recipes-rauc/bundles/update-bundle.bb` without raising `Task do_update-bundle does not exist`.
3. **Failure Propagation**:
   - If BitBake encounters an error, `create-rauc-bundle.sh` terminates immediately with exit code `1`.
4. **Artifact Presence & Verification**:
   - If no `.raucb` file is present at the end of the build, `create-rauc-bundle.sh` exits with exit code `1`.
5. **End-to-End Execution**:
   - `make yocto-bundle` runs to completion, builds the signed `.raucb` bundle, displays the bundle details, and exits with code `0`.
