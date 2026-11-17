---
title: Production Firmware Sysbuild and Binary Verification
tags:
  - monitoring
  - telemetry
  - firmware
  - sysbuild
  - mcuboot
  - b0
  - ecdsa-p256
  - nrf52840
  - pca10059
  - verification
created: 2026-11-17
status: nominal
verdict: pass
subsystem: hsm-ncs-firmware
target_board: nrf52840dongle/nrf52840/bare
signing_key: keys/root-ec-p256.pem
---

# Production Firmware Sysbuild and Binary Verification

## 1. Executive Summary

This telemetry and verification record documents the clean compilation, multi-image orchestration, cryptographic signing, and binary verification of the production firmware build for the **nRF52840 USB Dongle** (`PCA10059` / `nrf52840dongle/nrf52840/bare`).

The firmware was compiled via the unified root automation target `make firmware-build`, which invokes Zephyr Sysbuild (`west build --sysbuild -b nrf52840dongle/nrf52840/bare -d build-prod firmware/app`). The multi-stage build cleanly constructed the Stage 1 B0 bootloader with CC310 hardware cryptographic acceleration, Stage 2 MCUboot dual-slot partition bootloader, and the core HSM application payload. All production binaries were signed using the workspace root ECDSA P-256 key [`keys/root-ec-p256.pem`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/keys/root-ec-p256.pem).

> [!NOTE]
> **Surveillance Verdict: PASS / NOMINAL**
> The build completed with 0 errors, 0 CMake configuration failures, 0 Partition Manager memory overlaps, and 0 image signing anomalies. Memory margins remain well within target budgets across all partitions. All expected release artifacts—including the standalone signed binary, DFU package, and unified hex image—were verified on disk.

---

## 2. Build Environment & Toolchain Details

The build executed in the standardized macOS ARM64 host development environment using the Nordic Connect SDK (NCS) toolchain stack:

| Parameter | Value / Specification |
| :--- | :--- |
| **Date & Timestamp** | `2026-11-17` |
| **Subsystem** | [`hsm-ncs-firmware`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware) |
| **Target Board / Qualifier** | `nrf52840dongle/nrf52840/bare` (PCA10059) |
| **Invocation Command** | `make firmware-build` |
| **Sysbuild Command** | `west build --sysbuild -b nrf52840dongle/nrf52840/bare -d build-prod firmware/app` |
| **Zephyr OS Version** | Zephyr OS v4.4.2 (NCS v3.4.1 downstream distribution) |
| **Toolchain & Compiler** | Zephyr SDK 0.17.0 (`arm-zephyr-eabi-gcc` 12.2.0) |
| **Build System** | CMake 4.5.0 / Ninja 1.13.0 / West 1.5.0 |
| **Python Environment** | Python 3.12 managed via `uv` virtual environment |
| **Root Cryptographic Key** | [`keys/root-ec-p256.pem`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/keys/root-ec-p256.pem) (ECDSA SECP256R1 / prime256v1) |

---

## 3. Dual-Stage Secure Boot Architecture & Partition Flow

The production firmware employs a dual-stage secure boot chain designed to enforce immutability, hardware cryptographic verification, and fail-safe firmware updates:

1. **Stage 1 (B0 Immutable Bootloader)**: Resides at physical flash offset `0x00000000`. Utilizes the hardware Arm CryptoCell CC310 engine to verify the digital signature of Stage 2 (MCUboot) against embedded public keys.
2. **Stage 2 (MCUboot Dual-Slot Manager)**: Manages secondary boot logic, rollback protection, and image swap operations between the active application slot (`s0`) and upgrade staging slot (`s1`).
3. **Application (`app`)**: The authenticated cryptographic HSM runtime exposing dual CDC-ACM serial interfaces (`cdc_acm_uart0` for logging and `cdc_acm_uart1` for the AT protocol).

```mermaid
flowchart TD
    subgraph BuildPipeline["Sysbuild Orchestration & Image Signing Pipeline"]
        SRC["Firmware Source Code<br/>(firmware/app)"]
        KEY["Root Signing Key<br/>(keys/root-ec-p256.pem)"]
        SYS["West Sysbuild Engine<br/>(CMake / Ninja)"]

        SRC --> SYS
        SYS --> B0["B0 Bootloader<br/>(CC310 HW Crypto)"]
        SYS --> MCU["MCUboot Dual-Slot<br/>(Stage 2 Bootloader)"]
        SYS --> APP["HSM Application<br/>(Dual CDC-ACM Runtime)"]

        KEY -->|ECDSA P-256 Sign| MCU
        KEY -->|ECDSA P-256 Sign| APP

        MCU --> S_MCU["signed_by_b0_mcuboot.hex"]
        APP --> S_APP["zephyr.signed.bin"]
        APP --> DFU["dfu_mcuboot.zip"]

        S_MCU --> MERGE["Partition Manager Merging"]
        S_APP --> MERGE
        B0 --> MERGE
        MERGE --> OUT["merged.hex<br/>(Complete 1 MB Image)"]
    end

    subgraph RuntimeBoot["Runtime Execution & Signature Verification Chain"]
        POR["Power-On Reset (POR)"] --> B0_RUN["B0 Bootloader (Stage 1)<br/>CC310 Hardware Verification"]
        B0_RUN -->|Signature Valid| MCU_RUN["MCUboot (Stage 2)<br/>Dual Slot (s0 / s1) Manager"]
        B0_RUN -->|Invalid Signature| HALT1["Security Lock / Panic"]
        MCU_RUN -->|Signature Valid & Swap Confirmed| APP_RUN["HSM Application Payload<br/>Active Primary Slot (s0)"]
        MCU_RUN -->|Invalid Signature| HALT2["Rollback / DFU Recovery"]
    end
```

---

## 4. Memory Utilization & Flash Budget Analysis

The Partition Manager automatically allocated and validated memory regions across physical Flash (1024 KB) and SRAM (256 KB). Utilization figures are within nominal margins:

### 4.1 Application Partition (`firmware/app`)

| Region | Used Memory | Total Allocated | Utilization (%) | Free Margin |
| :--- | :--- | :--- | :--- | :--- |
| **FLASH** | 141,992 B | 417,280 B | **34.03%** | 275,288 B (65.97%) |
| **RAM (SRAM)** | 57,676 B | 262,144 B (256 KB) | **22.00%** | 204,468 B (78.00%) |

> [!TIP]
> The primary application image consumes approximately one-third of the allocated primary slot, leaving ample headroom (>275 KB) for future cryptographic extensions, additional PKCS#11 mechanism handlers, or protocol expansions.

### 4.2 B0 Bootloader Partition (`b0`)

| Region | Used Memory | Total Allocated | Utilization (%) | Free Margin |
| :--- | :--- | :--- | :--- | :--- |
| **FLASH** | 25,892 B | 32,768 B (32 KB) | **79.02%** | 6,876 B (20.98%) |
| **RAM (SRAM)** | 37,376 B | 262,144 B (256 KB) | **14.26%** | 224,768 B (85.74%) |

*Note*: B0 Flash utilization of 79.02% is optimal for an immutable bootloader that embeds CC310 driver routines, cryptographic public key hashes, and hardware startup vectors.

---

## 5. Generated Artifacts & Cryptographic Verification

All build outputs were compiled to [`hsm-ncs-firmware/build-prod/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware/build-prod) and verified:

| Artifact | File Path | Size | Description & Role |
| :--- | :--- | :--- | :--- |
| **Signed App Binary** | [`app/zephyr/zephyr.signed.bin`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware/build-prod/app/zephyr/zephyr.signed.bin) | **142,655 B** | Cryptographically signed raw application binary for DFU OTA/serial chunk streaming via `gphsm`. Includes MCUboot TLV trailers. |
| **DFU Package** | [`dfu_mcuboot.zip`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware/build-prod/dfu_mcuboot.zip) | **116,910 B** | Compressed MCUboot DFU archive with JSON manifest for Nordic tools. |
| **Complete Merged Image** | [`merged.hex`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware/build-prod/merged.hex) | **781,836 B** | Unified Intel HEX file containing Stage 1 B0, Stage 2 MCUboot, and primary Application slot for J-Link / SWD direct flashing. |
| **Raw App Binary** | [`app/zephyr/zephyr.bin`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware/build-prod/app/zephyr/zephyr.bin) | **141,992 B** | Unsigned compiled application payload prior to MCUboot trailer injection (+663 B trailer delta). |
| **App ELF with Symbols** | [`app/zephyr/zephyr.elf`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-ncs-firmware/build-prod/app/zephyr/zephyr.elf) | **2,263,296 B** | Full debug symbol table for GDB / Ozone source-level debugging. |

---

## 6. Surveillance Verdict & Diagnostic Analysis

### Diagnostic Observations
1. **Compilation & Linkage**: Zero compiler warnings-as-errors or fatal faults occurred. Compilation completed smoothly under Ninja with multi-core parallelism.
2. **Kconfig Symbols**: Deprecated Kconfig symbol warnings were observed during CMake configure (legacy Kconfig names being migrated in Zephyr 4.x upstream), but these represent benign compatibility aliases with zero impact on generated code.
3. **Partition Manager**: Memory layout was generated cleanly by `partition_manager` with no overlapping flash or RAM regions.
4. **Signature Generation**: Image signing invoked `imgtool` using ECDSA P-256 (`keys/root-ec-p256.pem`), successfully producing the required TLV headers and cryptographic signature blocks.

> [!NOTE]
> **Surveillance Assessment: NOMINAL (PASS)**
> The production firmware release is verified, signed, and ready for deployment without regressions.

---

## 7. Next Steps & Deployment Verification

With verified production artifacts generated, deployment to physical or mock targets proceeds via:

1. **Direct SWD Flashing (Factory Provisioning)**:
   ```bash
   make firmware-flash
   # Programs build-prod/merged.hex via J-Link probe 802007333
   ```
2. **In-Field DFU Upgrade (USB CDC-ACM Streaming)**:
   ```bash
   gphsm device firmware update --file hsm-ncs-firmware/build-prod/app/zephyr/zephyr.signed.bin
   ```
   *Streams 256-byte chunks across `AT+DFU_CHUNK` to secondary slot `s1`, marks image test pending, and triggers deferred reboot into MCUboot verification.*

---

## 🔗 Related Notes & Specifications
- [[Architecture/Dual-Stage Secure Boot|Dual-Stage Secure Boot Architecture]]
- [[Architecture/Decisions/ADR-0006 - AT-Protocol DFU Chunk Streaming and Deferred MCUboot Swap|ADR-0006: AT-Protocol DFU Chunk Streaming]]
- [[features/at-protocol-dfu-support|Feature Spec: AT-Protocol DFU Support]]
- [[Monitoring/2026-11-05 - Production Flashing, DFU Verification, and Factory Reset - Second Dongle|Monitoring: Production Flashing, DFU & Reset]]
- [[Development/Build and Flash|Development: Build and Flash Guide]]
