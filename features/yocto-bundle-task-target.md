---
title: "Feature: Declarative Kas Bundle Target Configuration & Strict RAUC Packaging Verification"
status: Approved
date: 2026-11-17
tags:
  - feature
  - architecture
  - yocto
  - kas
  - bitbake
  - rauc
  - ota
  - release
references:
  - "[[Architecture/Decisions/ADR-0035 - Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification|ADR-0035: Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification]]"
  - "[[Specification/Fix BitBake do_update-bundle Task Failure During make yocto-bundle|Technical Specification: Fix BitBake do_update-bundle Task Failure]]"
  - "[[Plan/Fix BitBake do_update-bundle Task Failure During make yocto-bundle Implementation Plan|Implementation Plan: Fix BitBake do_update-bundle Task Failure]]"
  - "[[Development/Yocto Build and RAUC Update Guide|Operational Guide: Yocto Build and RAUC Update Guide]]"
  - "[[00 - Index|Vault Index]]"
---

# Feature: Declarative Kas Bundle Target Configuration & Strict RAUC Packaging Verification

## 1. Feature Summary

This feature resolves the BitBake task execution failure (`Task do_update-bundle does not exist for target hsm-image-prod`) encountered during `make yocto-bundle` on the **air-gapped Raspberry Pi HSM OS** ([`hsm-yocto-offgrid-rpi`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)). It establishes a robust, declarative, and verifiable release bundling workflow:

1. **Declarative Kas Configuration (`kas-bundle.yml`)**: Introduces a dedicated Kas manifest inheriting `kas-prod.yml` and targeting `update-bundle` explicitly, adhering to Kas schema version 14.
2. **Proper BitBake Target Resolution**: Replaces the erroneous BitBake task invocation (`bitbake -c update-bundle hsm-image-prod`) with standard recipe compilation (`bitbake update-bundle`), correctly resolving `meta-hsm-os/recipes-rauc/bundles/update-bundle.bb`.
3. **Strict Error Propagation**: Removes the legacy silent fallback (`|| { ... if command -v rauc ... }`) in `scripts/create-rauc-bundle.sh` and enforces `set -euo pipefail`, ensuring that build or packaging errors immediately abort execution with a non-zero exit code.
4. **Post-Build Artifact Verification**: Implements deterministic artifact discovery in `build/deploy/images/${MACHINE}/`, validating that `.raucb` bundles were successfully generated, reporting their byte size and timestamp, and optionally copying them to canonical release directories.
5. **Machine Parameter Forwarding**: Propagates `MACHINE` throughout `Makefile` and `create-rauc-bundle.sh`, supporting multi-target Raspberry Pi builds (`raspberrypi0-2w-64`, `raspberrypi4-64`).

---

## 2. User Stories & Acceptance Criteria

### User Story 1: Reliable RAUC Bundle Generation
> *As a release engineer or firmware developer, I want `make yocto-bundle` to build the signed RAUC `.raucb` update bundle without failing on missing BitBake tasks, so that I can package and deploy operating system updates over air-gapped USB storage.*

- **AC-1.1**: Running `make yocto-bundle` compiles and packages the RAUC update bundle using Kas and containerized BitBake without raising `Task do_update-bundle does not exist`.
- **AC-1.2**: BitBake reuses existing cached artifacts from `build/sstate-cache/` for `hsm-image-prod`.
- **AC-1.3**: The build produces a valid cryptographically signed `.raucb` file in `build/deploy/images/${MACHINE}/`.

### User Story 2: Fail-Fast Build Error Handling
> *As a DevOps engineer, I want bundle build failures to terminate immediately with a non-zero exit code, so that broken builds or missing signing certificates are never silently reported as successful.*

- **AC-2.1**: If BitBake encounters a syntax error, missing recipe, or signing key failure, `create-rauc-bundle.sh` exits immediately with status `1`.
- **AC-2.2**: The build script does not attempt or fall back to an unverified native host bundling command that swallows errors.
- **AC-2.3**: If the build terminates without producing a `.raucb` file, the script logs an explicit error and exits with status `1`.

### User Story 3: Machine-Specific Target Customization
> *As a platform engineer, I want to build update bundles for different Raspberry Pi hardware variants by passing `MACHINE=<model>`, so that release automation can support the full device matrix.*

- **AC-3.1**: Passing `MACHINE=raspberrypi4-64` builds and verifies bundles in `build/deploy/images/raspberrypi4-64/`.
- **AC-3.2**: Default behavior without parameters continues targeting `raspberrypi0-2w-64`.

---

## 3. Architecture & Traceability Matrix

| Capability Track | Architecture Decision Record (ADR) | Target Components |
| :--- | :--- | :--- |
| **Declarative Bundle Manifest** | [[Architecture/Decisions/ADR-0035 - Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification\|ADR-0035]] | `kas-bundle.yml` |
| **Strict Script & Artifact Guard** | [[Architecture/Decisions/ADR-0035 - Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification\|ADR-0035]] | `scripts/create-rauc-bundle.sh` |
| **Makefile Machine Propagation** | [[Architecture/Decisions/ADR-0035 - Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification\|ADR-0035]] | `hsm-yocto-offgrid-rpi/Makefile` |

---

## 4. Verification & Testing

- **YAML Validation**: Verified `kas-bundle.yml` conforms to version 14 and resolves target `update-bundle`.
- **Shell Syntax**: Verified `scripts/create-rauc-bundle.sh` passes `bash -n`.
- **Recipe Dry-Run**: Confirmed `update-bundle.bb` parses cleanly inside Kas container via `bitbake -p update-bundle`.
- **End-to-End Build**: Executed `make yocto-bundle` and confirmed signed `.raucb` emission.
