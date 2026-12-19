---
title: "Implementation Plan: Fix BitBake do_update-bundle Task Failure During make yocto-bundle"
status: Approved
date: 2026-11-17
tags:
  - plan
  - architecture
  - yocto
  - kas
  - bitbake
  - rauc
  - ota
references:
  - "[[Architecture/Decisions/ADR-0035 - Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification|ADR-0035: Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification]]"
  - "[[Specification/Fix BitBake do_update-bundle Task Failure During make yocto-bundle|Technical Specification: Fix BitBake do_update-bundle Task Failure]]"
  - "[[features/yocto-bundle-task-target|Feature Specification: Declarative Kas Bundle Target Configuration & Strict RAUC Packaging Verification]]"
  - "[[Development/Yocto Build and RAUC Update Guide|Operational Guide: Yocto Build and RAUC Update Guide]]"
  - "[[00 - Index|Vault Index]]"
---

# Implementation Plan: Fix BitBake `do_update-bundle` Task Failure During `make yocto-bundle`

- **Date**: 2026-11-17
- **Target Specification**: [[Specification/Fix BitBake do_update-bundle Task Failure During make yocto-bundle|Technical Specification: Fix BitBake do_update-bundle Task Failure]]
- **Primary Repository**: [`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)
- **Parent Repository**: [`nrf52840-hsm (root)`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm)

---

## 1. Executive Summary

This plan outlines the atomic implementation steps to resolve the BitBake task error (`Task do_update-bundle does not exist for target hsm-image-prod`) encountered during `make yocto-bundle`.

### Root Cause Remediation
BitBake expects `update-bundle` as an independent target recipe (`bitbake update-bundle`), not as a task argument on the rootfs image recipe (`bitbake -c update-bundle hsm-image-prod`). We will define a declarative Kas bundle configuration file ([`kas-bundle.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/kas-bundle.yml)), align [`create-rauc-bundle.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/scripts/create-rauc-bundle.sh) to execute `kas build kas-bundle.yml` with strict error handling (`set -euo pipefail`), eliminate the broken local fallback block, and implement post-build artifact verification for `.raucb` bundles.

---

## 2. Multi-Repository Breakdown & Branch Strategy

| Repository | Scope | Branch Name | Base Branch |
| :--- | :--- | :--- | :--- |
| [`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) | Target fixes (`kas-bundle.yml`, `scripts/create-rauc-bundle.sh`, `Makefile`) | `bugfix/yocto-bundle-task-target` | `main` |
| [`nrf52840-hsm (root)`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm) | Integration verification only (`make yocto-bundle`) | `main` (no code changes required) | `main` |

---

## 3. Local Deployment Assessment

> [!NOTE]
> **Local Deployment Assessment (`coding-deploy`)**: **Not Required**
> 
> - **Rationale**: The affected repository [`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi) is an air-gapped embedded Linux operating system distribution built using Yocto/BitBake inside a containerized build environment. It produces static disk images and signed RAUC A/B firmware update bundles (`.raucb`) for physical Raspberry Pi devices.
> - **Inspection Findings**: No Docker Compose manifests (`docker-compose.yml`), Kubernetes Helm charts, local service daemons, or web server deployment scripts exist for continuous local execution.
> - **Verification Workflow**: Verification occurs via host/containerized BitBake parsing dry-runs, Kas configuration validation, and end-to-end bundle creation artifact checks rather than running long-lived background service containers.

---

## 4. Implementation Steps

```mermaid
flowchart TD
    A[Step 1: Create Branch bugfix/yocto-bundle-task-target] --> B[Step 2: Create kas-bundle.yml]
    B --> C[Step 3: Refactor scripts/create-rauc-bundle.sh]
    C --> D[Step 4: Update hsm-yocto-offgrid-rpi/Makefile]
    D --> E[Step 5: Syntactic & Semantic Validation]
    E --> F[Step 6: BitBake Recipe Dry-Run & Full Verification]
```

### Step 1: Branch Creation
- **Repository**: [`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)
- **Command**:
  ```bash
  git -C hsm-yocto-offgrid-rpi checkout -b bugfix/yocto-bundle-task-target
  ```
- **Validation**: `git branch --show-current` outputs `bugfix/yocto-bundle-task-target`.

---

### Step 2: Create Declarative Kas Bundle Configuration (`kas-bundle.yml`)
- **Repository**: [`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)
- **File to Create**: `kas-bundle.yml`
- **Content Specification**:
  ```yaml
  header:
    version: 14
    includes:
      - kas-prod.yml

  target: update-bundle
  ```
- **Rationale**:
  - Sets Kas configuration schema version to 14.
  - Inherits all production hardening settings, layer definitions, and RAUC key variables from `kas-prod.yml` and `kas-project.yml`.
  - Replaces default target `hsm-image-prod` with `update-bundle`. BitBake will build the `update-bundle` recipe using task `build` (`bitbake update-bundle`), pulling in `hsm-image-prod` as an input dependency via `RAUC_SLOT_rootfs = "hsm-image-prod"`.

---

### Step 3: Refactor Bundle Creation Script (`scripts/create-rauc-bundle.sh`)
- **Repository**: [`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)
- **File to Modify**: `scripts/create-rauc-bundle.sh`
- **Changes**:
  1. **Strict shell execution flags**: Ensure `set -euo pipefail` is enforced.
  2. **Target Machine Resolution**:
     ```bash
     MACHINE="${MACHINE:-${KAS_MACHINE:-raspberrypi0-2w-64}}"
     export KAS_MACHINE="${MACHINE}"
     ```
  3. **Execute Kas with `kas-bundle.yml`**:
     ```bash
     "${SCRIPT_DIR}/run-kas.sh" build kas-bundle.yml
     ```
  4. **Eliminate silent error swallowing**:
     Remove the `|| { ... if command -v rauc ... }` fallback block.
  5. **Post-Build Artifact Verification**:
     - Define deploy image directory: `DEPLOY_DIR="${REPO_DIR}/build/deploy/images/${MACHINE}"`
     - Match generated bundle(s): `BUNDLE_FILES=($(find "${DEPLOY_DIR}" -maxdepth 1 -name "*.raucb" -type f 2>/dev/null || true))`
     - If `${#BUNDLE_FILES[@]} -eq 0`:
       - Print: `ERROR: No RAUC update bundle (*.raucb) found in ${DEPLOY_DIR}`
       - Exit with code `1`
     - If bundle(s) found:
       - Ensure canonical output directory exists: `mkdir -p "${OUTPUT_DIR}"`
       - Copy/symlink active bundle to `${OUTPUT_DIR}/update-bundle.raucb`
       - Display bundle path, byte size, and timestamp
       - Exit with code `0`

---

### Step 4: Ensure Parameter Forwarding in `hsm-yocto-offgrid-rpi/Makefile`
- **Repository**: [`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)
- **File to Modify**: `Makefile`
- **Changes**:
  Ensure the `bundle` target forwards `MACHINE`:
  ```makefile
  bundle: check-docker keys
  	@echo "==> Creating Signed RAUC A/B Update Bundle (MACHINE=$(MACHINE))..."
  	@MACHINE=$(MACHINE) ./scripts/create-rauc-bundle.sh
  ```
- **Rationale**: Ensures commands such as `make bundle MACHINE=raspberrypi4-64` or `make -C hsm-yocto-offgrid-rpi bundle MACHINE=raspberrypi3-64` consistently resolve the target machine throughout the build and verification phases.

---

## 5. Verification & Quality Assurance Plan

### 5.1 Verification Matrix

| Verification ID | Check | Target | Expected Outcome |
| :--- | :--- | :--- | :--- |
| **V-01** | YAML Syntax Validation | `kas-bundle.yml` | Valid YAML structure with `version: 14`, `includes: [kas-prod.yml]`, `target: update-bundle`. |
| **V-02** | Kas Dry-run / Target Resolution | Kas execution | Kas evaluates `update-bundle` as the sole BitBake target without syntax errors. |
| **V-03** | Shell Script Syntax Check | `scripts/create-rauc-bundle.sh` | `bash -n scripts/create-rauc-bundle.sh` succeeds with zero errors. |
| **V-04** | BitBake Recipe Resolution | Container BitBake parse | BitBake parses `update-bundle.bb` without raising `Task do_update-bundle does not exist`. |
| **V-05** | Error Trapping Test | Exit code verification | Forcing an error in BitBake causes `create-rauc-bundle.sh` to exit non-zero immediately. |
| **V-06** | End-to-End Build & Artifact Output | `make yocto-bundle` | Exits 0, produces `.raucb` file in `build/deploy/images/${MACHINE}/`, displays artifact metadata. |

### 5.2 Verification Commands
```bash
# 1. Validate YAML syntax
python3 -c "import yaml; data = yaml.safe_load(open('hsm-yocto-offgrid-rpi/kas-bundle.yml')); assert data['header']['version'] == 14; assert data['target'] == 'update-bundle'; print('kas-bundle.yml syntax valid')"

# 2. Validate bash syntax
bash -n hsm-yocto-offgrid-rpi/scripts/create-rauc-bundle.sh

# 3. Dry-run BitBake recipe parse inside Kas container
cd hsm-yocto-offgrid-rpi && ./scripts/run-kas.sh shell kas-bundle.yml -c "bitbake -p update-bundle"

# 4. End-to-end bundle creation
make yocto-bundle
```

---

## 6. Rollback & Recovery Strategy

If an unexpected regression occurs during development:
1. Revert changes in `hsm-yocto-offgrid-rpi`:
   ```bash
   git -C hsm-yocto-offgrid-rpi checkout main
   git -C hsm-yocto-offgrid-rpi branch -D bugfix/yocto-bundle-task-target
   ```
2. Clean build cache if any intermediate state is corrupted:
   ```bash
   make yocto-clean
   ```
