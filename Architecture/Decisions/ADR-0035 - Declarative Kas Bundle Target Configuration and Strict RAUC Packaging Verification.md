---
title: "ADR-0035: Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification"
status: Accepted
date: 2026-11-17
tags:
  - adr
  - architecture
  - yocto
  - kas
  - bitbake
  - rauc
  - ota
  - release
  - build-system
deciders:
  - Workspace System Architect
  - Embedded OS Lead
  - Build & Release Engineer
references:
  - "[[Architecture/Decisions/ADR-0008 - Internalize RPi RAUC Integration into meta-hsm-os|ADR-0008: Internalize RPi RAUC Integration into meta-hsm-os]]"
  - "[[Architecture/Decisions/ADR-0030 - Sub-Repository Workspace Cleanliness via Encapsulated Build Directory|ADR-0030: Sub-Repository Workspace Cleanliness via Encapsulated Build Directory]]"
  - "[[Specification/Fix BitBake do_update-bundle Task Failure During make yocto-bundle|Technical Specification: Fix BitBake do_update-bundle Task Failure]]"
  - "[[Plan/Fix BitBake do_update-bundle Task Failure During make yocto-bundle Implementation Plan|Implementation Plan: Fix BitBake do_update-bundle Task Failure]]"
  - "[[features/yocto-bundle-task-target|Feature Specification: Declarative Kas Bundle Target Configuration & Strict RAUC Packaging Verification]]"
  - "[[Development/Yocto Build and RAUC Update Guide|Operational Guide: Yocto Build and RAUC Update Guide]]"
  - "[[00 - Index|Vault Index]]"
---

# ADR-0035: Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification

## Context & Problem Statement

The Hardware Security Module (HSM) air-gapped operating system ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)) delivers system upgrades using RAUC (Robust Auto-Update Controller) via cryptographically signed dual-slot (A/B) `.raucb` update bundles.

During workspace root automation via `make yocto-bundle` (which delegates to `hsm-yocto-offgrid-rpi/scripts/create-rauc-bundle.sh`), the build aborted with a fatal BitBake recipe task resolution failure:

```text
ERROR: Task do_update-bundle does not exist for target hsm-image-prod (/repo/build/../meta-hsm-os/recipes-core/images/hsm-image-prod.bb:do_update-bundle)
ERROR: Command execution failed: 1
Command "/repo/build/repos/bitbake/bin/bitbake -c update-bundle hsm-image-prod" failed with error 1
```

### Analysis of the Defect

1. **Task vs. Target Misconception in Kas CLI Arguments**:
   - In Kas CLI syntax, `-c, --cmd, --task <TASK>` specifies the BitBake task name (which maps to `do_<task>`).
   - The `--target <TARGET>` flag or the declarative `target:` field in the YAML specification determines the recipe to build.
   - `create-rauc-bundle.sh` executed:
     ```bash
     "${SCRIPT_DIR}/run-kas.sh" build kas-prod.yml -c update-bundle
     ```
   - Because `kas-prod.yml` defines `target: hsm-image-prod`, Kas passed `-c update-bundle hsm-image-prod` to BitBake. BitBake attempted to execute task `do_update-bundle` on the `hsm-image-prod.bb` image recipe. Because image recipes inherit `core-image.bbclass` / `image.bbclass`, they provide tasks such as `do_image`, `do_rootfs`, and `do_build`, but no `do_update-bundle` task exists.
2. **Standalone Bundle Recipe Architecture**:
   - In `meta-hsm-os/recipes-rauc/bundles/update-bundle.bb`, `update-bundle` is a distinct recipe inheriting `meta-rauc`'s `bundle.bbclass`:
     ```bitbake
     inherit bundle
     RAUC_BUNDLE_SLOTS = "rootfs"
     RAUC_SLOT_rootfs = "hsm-image-prod"
     RAUC_SLOT_rootfs[type] = "image"
     ```
   - To build this recipe, BitBake must be invoked with `bitbake update-bundle` (task `build`), which automatically pulls in `hsm-image-prod` as an input dependency and signs the encapsulated filesystem bundle.
3. **Silent Error Swallowing in Shell Fallback**:
   - `create-rauc-bundle.sh` attempted to catch BitBake errors with a fallback block:
     ```bash
     "${SCRIPT_DIR}/run-kas.sh" build kas-prod.yml -c update-bundle || {
         echo "Notice: Native RAUC host bundling fallback can be executed if rauc is installed locally."
         if command -v rauc >/dev/null 2>&1; then
             ...
         fi
     }
     echo "==> Update bundle packaging process complete."
     ```
   - On standard developer host workstations (such as macOS or non-embedded Linux), `rauc` is not installed natively. The fallback block evaluated to a no-op and exited with return code `0`, erroneously reporting success while leaving zero `.raucb` artifacts generated.

---

## Decision Drivers

- **Zero Tolerance for Silent Build Failures**: Build scripts must fail immediately and loudly (`set -euo pipefail`) if any compiler, container, or BitBake task fails.
- **Declarative Configuration Parity**: Avoid imperative CLI overrides (`-c`, `--target`) in shell scripts; maintain consistency with `kas-dev.yml` and `kas-prod.yml` by declaring a dedicated Kas configuration file.
- **Cache & Shared State Preservation**: Must inherit all production hardening settings, layer definitions, and RAUC key variables from `kas-prod.yml` and `kas-project.yml` without rebuilding `sstate-cache`.
- **Target Architecture Adaptability**: Seamlessly respect `MACHINE` parameter overrides (e.g., `raspberrypi0-2w-64`, `raspberrypi4-64`).
- **Verifiable Artifact Output**: Conclusively check for generated `*.raucb` files in the deploy directory before exiting.

---

## Considered Options

### Option 1: Imperative Kas CLI Target Override
- **Description**: Modify `create-rauc-bundle.sh` to run:
  ```bash
  "${SCRIPT_DIR}/run-kas.sh" build kas-prod.yml --target update-bundle
  ```
- **Pros**: Does not require creating a new YAML file.
- **Cons**: Conflates `kas-prod.yml` (whose primary declared target is `hsm-image-prod`) with bundle generation; lacks a clean declarative configuration entrypoint for developers who run `kas build` directly.

### Option 2: Declarative `kas-bundle.yml` + Strict Script Guard (Accepted)
- **Description**: 
  1. Author a dedicated declarative Kas configuration `kas-bundle.yml` inheriting `kas-prod.yml` with `target: update-bundle`.
  2. Invoke `run-kas.sh build kas-bundle.yml` in `create-rauc-bundle.sh`.
  3. Enforce strict shell error handling (`set -euo pipefail`), eliminate the silent host fallback, and perform post-build `.raucb` existence validation.
- **Pros**: Clean separation of concerns, purely declarative Kas target specification, full inheritance of production hardening, fail-fast verification, and deterministic error propagation.
- **Cons**: Adds one small YAML configuration file (`kas-bundle.yml`).

---

## Decision Outcome

**Chosen Option: Option 2 (Declarative `kas-bundle.yml` + Strict Script Guard)**.

### Detailed Architecture

```mermaid
sequenceDiagram
    autonumber
    actor Developer
    participant RootMake as Root Makefile
    participant SubMake as hsm-yocto-offgrid-rpi/Makefile
    participant Script as scripts/create-rauc-bundle.sh
    participant RunKas as scripts/run-kas.sh
    participant Container as Docker/Podman (Kas Container)
    participant BitBake as BitBake (in container)
    participant Deploy as build/deploy/images/${MACHINE}/

    Developer->>RootMake: make yocto-bundle
    RootMake->>SubMake: $(MAKE) -C hsm-yocto-offgrid-rpi bundle
    SubMake->>Script: ./scripts/create-rauc-bundle.sh (MACHINE=...)
    Script->>Script: ./scripts/generate-rauc-keys.sh
    Script->>RunKas: run-kas.sh build kas-bundle.yml
    RunKas->>Container: kas build kas-bundle.yml
    Note over Container,BitBake: Resolves target: update-bundle<br/>Task: do_build (bitbake update-bundle)
    Container->>BitBake: bitbake update-bundle
    BitBake->>BitBake: Reuses sstate for hsm-image-prod<br/>Executes update-bundle:do_bundle
    BitBake->>Deploy: Generates update-bundle-${MACHINE}.raucb
    Container-->>RunKas: Exit 0
    RunKas-->>Script: Exit 0
    Script->>Script: Verify *.raucb in deploy directory
    alt Artifact present
        Script-->>SubMake: Print bundle metadata & Exit 0
        SubMake-->>Developer: SUCCESS
    else Artifact missing
        Script-->>SubMake: Print error & Exit 1
        SubMake-->>Developer: FATAL ERROR
    end
```

### 1. Declarative Kas Bundle Configuration (`kas-bundle.yml`)

Located at [`hsm-yocto-offgrid-rpi/kas-bundle.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/kas-bundle.yml):

```yaml
header:
  version: 14
  includes:
    - kas-prod.yml

target: update-bundle
```

- **Header Version 14**: Conforms to modern Kas schema.
- **Includes `kas-prod.yml`**: Automatically brings in `kas-project.yml`, repository layer definitions, production hardening flags (`HSM_DEV_MODE=0`, read-only rootfs), and RAUC x509 certificate paths (`RAUC_KEYRING_FILE`, `RAUC_KEY_FILE`, `RAUC_CERT_FILE`).
- **Target `update-bundle`**: Instructs BitBake to build `update-bundle.bb` via default task `build`.

### 2. Refactored `scripts/create-rauc-bundle.sh`

1. **Strict Shell Flags**: Enforce `set -euo pipefail`.
2. **Dynamic Machine Forwarding**:
   ```bash
   MACHINE="${MACHINE:-${KAS_MACHINE:-raspberrypi0-2w-64}}"
   export KAS_MACHINE="${MACHINE}"
   ```
3. **Targeted Kas Build**:
   ```bash
   "${SCRIPT_DIR}/run-kas.sh" build kas-bundle.yml
   ```
4. **Purged Broken Fallback**: Completely removed the silent `|| { ... if command -v rauc ... }` block.
5. **Artifact Validation & Reporting**:
   - Scans `${REPO_DIR}/build/deploy/images/${MACHINE}` for `*.raucb`.
   - If not found, prints an error message and terminates with exit code `1`.
   - If found, displays file path, byte size, and timestamp, and copies/symlinks to canonical output `${REPO_DIR}/build/deploy/bundles/update-bundle.raucb`.

### 3. Sub-Repository Makefile Parameter Forwarding

Ensures the sub-repository `Makefile` forwards `MACHINE`:
```makefile
bundle: check-docker keys
	@echo "==> Creating Signed RAUC A/B Update Bundle (MACHINE=$(MACHINE))..."
	@MACHINE=$(MACHINE) ./scripts/create-rauc-bundle.sh
```

---

## Consequences

### Positive
- **Deterministic Build Termination**: Any failure inside the container or BitBake halts the process immediately with an actionable non-zero exit code.
- **Proper BitBake Recipe Targeting**: Correctly invokes `bitbake update-bundle` without task mismatches or pseudo-task errors.
- **Preserved Sstate Caching**: Reuses pre-compiled `hsm-image-prod` artifacts from `build/sstate-cache/`, producing signed bundles rapidly without full operating system re-compilation.
- **Clean Developer UX**: Verifies generated `.raucb` files and prints human-readable file sizes and locations upon completion.

### Negative / Trade-offs
- Requires developers running local builds to ensure Docker or Podman has sufficient memory allocated for BitBake bundle packaging.

---

## Compliance & Verification

1. **Kas Configuration Validation**:
   ```bash
   python3 -c "import yaml; data = yaml.safe_load(open('hsm-yocto-offgrid-rpi/kas-bundle.yml')); assert data['target'] == 'update-bundle'"
   ```
2. **Shell Script Syntax**:
   ```bash
   bash -n hsm-yocto-offgrid-rpi/scripts/create-rauc-bundle.sh
   ```
3. **BitBake Dry-Run Target Resolution**:
   ```bash
   cd hsm-yocto-offgrid-rpi && ./scripts/run-kas.sh shell kas-bundle.yml -c "bitbake -p update-bundle"
   ```
4. **End-to-End Build**:
   ```bash
   make yocto-bundle
   ```
