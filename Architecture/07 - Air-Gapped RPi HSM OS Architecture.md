---
title: Air-Gapped RPi HSM OS Architecture
tags:
  - architecture
  - yocto
  - embedded-linux
  - security
  - air-gap
  - rauc
  - rpi
created: 2026-11-01
updated: 2026-12-22
status: Approved
repository: rpi-z2w-yocto-hsm
---

# Air-Gapped RPi HSM OS Architecture

The **`rpi-z2w-yocto-hsm`** sub-repository provides an ultra-hardened, air-gapped, 64-bit embedded Linux operating system built with the **Yocto Project 6.1 (`blacksail`)**, **BitBake 2.20**, and **Linux Kernel 6.12+**. It transforms a Raspberry Pi appliance into a dedicated cryptographic workstation for the nRF52840 HSM Dongle (`PCA10059`), ensuring absolute physical and network isolation during root key generation, key ceremony signing, firmware provisioning, and PKCS#11 operations.

---

## 1. System Purpose & Threat Model

### 1.1 Purpose
Standard host operating systems (macOS, Windows, general Linux distributions) present significant attack surfaces: active network interfaces, background background daemons, persistent log retention, telemetry agents, writable root filesystems, and unconstrained peripheral buses. 

`rpi-z2w-yocto-hsm` delivers a purpose-built, minimal appliance image that enforces the principle of least privilege, strict physical air-gapping, and non-volatile immutability.

### 1.2 Threat Model & Security Invariants

```mermaid
flowchart TD
    subgraph Threats ["Threat Vectors & Mitigations"]
        T1["Network Infiltration / Remote Code Exec"] --> M1["Hardware DTB & Kernel Disable of WiFi, BLE, Ethernet\n+ nftables 100% Total-Drop Firewall"]
        T2["Rootfs Tampering / Malware Persistence"] --> M2["Read-Only Root Filesystem (ext4 / squashfs)\nImmutable A/B Partitions + RAM Overlays"]
        T3["Side-Channel / Core Dump Leakage"] --> M3["Quiet Kernel Logging, Disabled Syslog / Journald on Disk,\nRAM-Only volatile storage"]
        T4["Physical Port / Hardware Header Attacks"] --> M4["GPIO headers disabled in DTB,\nStrict USB VID/PID whitelist"]
        T5["Malicious Firmware / OS Updates"] --> M5["Dual-Slot RAUC A/B Updates\nx509 ECDSA/RSA Cryptographic Verification"]
        T6["Accidental Dongle Port Exposure"] --> M6["nrf52840-hsm-kmod Driver\nProduction Mode: Binds AT Data Channel only, suppresses Logger"]
        T7["Root Privilege Escalation"] --> M7["Root account locked (usermod -L root),\nDedicated unprivileged user hsmutil"]
    end
```

The system establishes seven foundational security invariants:

1. **Total Physical Air-Gap**: WiFi, Bluetooth, and Ethernet controller drivers are stripped from the kernel defconfig and hardware pins are disabled in the device tree overlay. Even if network hardware is physically present, the OS kernel possesses no drivers or peripheral clocks to activate them.
2. **Total Packet Drop (`nftables`)**: An unconditional `nftables` policy drops 100% of inbound, outbound, and forwarded traffic. In the event a rogue USB network adapter is attached, all network traffic is discarded at the netfilter ingress layer.
3. **Immutable Read-Only Filesystem & Volatile Overlays**: The active OS runs from a read-only rootfs (`ext4` or `squashfs`). No persistent modifications to system binaries, configurations, or libraries survive a reboot. Volatile operational state resides strictly in RAM (`tmpfs` mounts for `/media` and `/home/hsmutil`, and `overlayfs` on `/etc` backed by `/run`).
4. **Zero SSH / Remote Access**: SSH daemons (`dropbear`, `openssh-server`), Telnet, and remote terminal services are completely excluded from the package manifest. Console access is restricted exclusively to the physical HDMI display (`tty1`) with forced hotplug support.
5. **Deterministic Cryptographic Channel Binding**: Out-of-tree kernel driver `nrf52840-hsm-kmod` detects nRF52840 dongles (`0x1209:0x0001`), creates role-based `/dev/tty.hsm<ble_address>` (AT channel) and `/dev/tty.hsm<ble_address>-debug` (development debug console) nodes, and in production mode strictly binds the AT command channel (`cdc_acm_uart1`) while completely suppressing the debug logging port (`cdc_acm_uart0`). The default `cdc_acm` driver is blacklisted.
6. **Zero Log Retention**: In production mode, systemd journald is configured with `Storage=none` and forwards to syslog/kmsg/console are disabled, preventing forensic data recovery from RAM or flash.
7. **Strict Superuser Lockdown**: In production images, the `root` superuser account is explicitly locked (`usermod -L root`). Operators execute operations through the unprivileged `hsmutil` user account, utilizing setuid root helpers (`hsm-set-date`) only for strictly scoped operations.

---

## 2. Hardware Topology & Platform Support

The operating system targets 64-bit ARM (`aarch64`) Raspberry Pi platforms equipped with the **Waveshare USB HAT (B)** to expand USB host ports for multiple HSM dongles and offline mass storage devices.

```mermaid
graph TD
    subgraph Appliance ["Physical Appliance Assembly"]
        RPI["Raspberry Pi 64-bit Board\n(Zero 2 W / 3 / 4 / 5)"]
        HAT["Waveshare USB HAT (B)\n(4-Port USB 2.0 Hub + GPIO Passthrough)"]
        HDMI["Physical HDMI Monitor (tty1)\nDirect Local Operator Console"]
        KEYBOARD["USB Keyboard"]
        
        RPI === HAT
        RPI --- HDMI
        HAT --- KEYBOARD
        
        subgraph Ports ["Waveshare USB Ports"]
            DONGLE1["nRF52840 HSM Dongle #1\n(/dev/tty.hsm<BLE1>)"]
            DONGLE2["nRF52840 HSM Dongle #2\n(/dev/tty.hsm<BLE2>)"]
            STORAGE["USB Flash Drive (FAT32/ext4)\n(Automounted /media/usb-*)"]
        end
        
        HAT --- DONGLE1
        HAT --- DONGLE2
        HAT --- STORAGE
    end
```

### Supported Hardware Targets
- **Primary / Reference Target**: `raspberrypi0-2w-64` (Raspberry Pi Zero 2 W, BCM2710A1, 512 MB LPDDR2). Minimal power draw and ultra-compact form factor.
- **Performance Targets**: `raspberrypi3-64`, `raspberrypi4-64`, `raspberrypi5`. Supported through Kas build overrides for faster cryptographic batch operations and desktop ergonomics.
- **Hardware Integration Details**: See [[Hardware/Waveshare USB HAT (B) Integration|Waveshare USB HAT (B) Integration Specification]].

---

## 3. Yocto Layer Structure (`meta-hsm-os`)

The custom layer [`meta-hsm-os/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os) contains all recipes, configuration fragments, services, and kernel modules required for the air-gapped system.

```text
meta-hsm-os/
├── conf/
│   └── layer.conf                          # Layer configuration (Blacksail 6.1 compatibility)
├── classes/
│   └── rauc-integration.bbclass           # Internalized Raspberry Pi RAUC A/B integration
├── recipes-bsp/
│   ├── bootfiles/
│   │   ├── rpi-cmdline.bbappend            # Boot visibility cmdline (dual console dev vs quiet prod)
│   │   └── rpi-config_%.bbappend          # config.txt: dwc2 host mode, hdmi force hotplug, no wifi/bt
│   ├── rpi-u-boot-scr/
│   │   ├── files/boot.cmd.in               # Dual-slot A/B U-Boot boot script template
│   │   └── rpi-u-boot-scr.bbappend         # Generates boot.scr with RAUC fallback logic & prod silence
│   └── u-boot/
│       ├── files/silent-boot.cfg           # Hardened non-interactive silent boot (CONFIG_BOOTDELAY=-2)
│       ├── files/squashfs.cfg              # SquashFS support Kconfig fragment
│       └── u-boot_%.bbappend               # Injects modular Kconfig fragments conditionally
├── recipes-connectivity/
│   └── nftables/
│       ├── files/nftables.conf             # 100% total-drop ingress/egress/forward firewall rules
│       ├── files/nftables-load.service     # Systemd boot service loading nftables rules
│       └── nftables-rules.bb               # Rules installation recipe
├── recipes-core/
│   ├── base-files/
│   │   ├── files/fstab                     # Persistent /data partition mount (/dev/mmcblk0p4)
│   │   └── base-files_%.bbappend           # Injects custom fstab
│   ├── images/
│   │   ├── hsm-image-base.bb               # Base image definition (read-only-rootfs, libpwquality)
│   │   ├── hsm-image-dev.bb                # Dev image (root login, sudo, allow-root-login, strace)
│   │   └── hsm-image-prod.bb               # Prod image (locked root, quiet kernel, strict lockdown)
│   ├── init-wizard/
│   │   ├── files/first-login-wizard.sh     # Interactive first-login setup (pwd pre-check, loadkeys)
│   │   ├── files/clock-setup.sh            # Interactive every-login UTC timestamp synchronization
│   │   ├── files/hsm-set-date.c            # Setuid root C helper for unprivileged date updates
│   │   ├── files/hsm-profile.sh            # /etc/profile.d/hsm-login.sh shell hook
│   │   └── init-wizard.bb                  # Init wizard packaging recipe
│   ├── systemd-journald-airgap/
│   │   ├── files/journald-dev.conf         # Storage=volatile (64M RAM buffer)
│   │   ├── files/journald-prod.conf        # Storage=none (zero log retention)
│   │   └── systemd-journald-airgap.bb      # Journald drop-in configuration recipe
│   ├── udev/
│   │   ├── files/raspberrypi-rauc.rules    # Custom RAUC rootfs symlink rules
│   │   └── udev-extraconf_%.bbappend       # Injects RAUC udev rules
│   ├── users/
│   │   └── hsmutil-user.bb                 # Creates hsmutil account (default: password), groups, dev sudoers
│   └── volatile-storage/
│       ├── files/hsm-setup-volatile.sh     # Mounts /media tmpfs, /etc overlayfs, /home/hsmutil tmpfs
│       ├── files/hsm-volatile-storage.service # Early boot service running setup script
│       └── volatile-storage.bb             # Volatile storage unit recipe
├── recipes-extended/
│   ├── libpwquality/
│   │   ├── files/common-password           # PAM common-password with pam_pwquality.so enforcement
│   │   ├── files/pwquality.conf            # Complexity rules (minlen=10, credits, maxrepeat, maxsequence)
│   │   └── libpwquality_%.bbappend         # Installs PAM configuration and security parameters
│   ├── pam/
│   │   └── libpam_%.bbappend               # PAM subsystem tuning
│   ├── shadow/
│   │   ├── shadow_%.bbappend               # Enforces PASS_MAX_DAYS 90 in target /etc/login.defs
│   │   └── shadow-sysroot_%.bbappend       # Enforces PASS_MAX_DAYS 90 in sysroot /etc/login.defs
│   └── sudo/
│       └── sudo_%.bbappend                 # Sudoers configuration for dev image
├── recipes-kernel/
│   ├── linux/
│   │   ├── files/hardened.cfg              # Kernel defconfig fragment (no net, security hardening)
│   │   ├── files/rauc.cfg                  # RAUC kernel support (loop, squashfs)
│   │   └── linux-raspberrypi_%.bbappend    # Kernel append injecting hardened.cfg and rauc.cfg
│   └── nrf52840-hsm-kmod/
│       ├── files/nrf52840_hsm.c            # Out-of-tree kernel driver for USB 0x1209:0x0001 (6.12+ llseek)
│       ├── files/blacklist-cdc-acm.conf    # Modprobe blacklist preventing cdc_acm driver binding
│       ├── files/99-nrf52840-hsm.rules     # Udev rules for /dev/tty.hsm* permissions (dialout, 0660)
│       ├── files/Makefile                  # Kernel module build Makefile
│       └── nrf52840-hsm-kmod.bb            # Kernel module bitbake recipe (${UNPACKDIR} migration)
├── recipes-rauc/
│   └── bundles/
│       └── update-bundle.bb                # RAUC update bundle recipe (.raucb)
├── recipes-support/
│   ├── hsmutil/
│   │   ├── files/hsmutil-arm64             # Pre-compiled Go 1.24+ ARM64 binary
│   │   └── hsmutil.bb                      # Installs binary to /usr/local/bin/hsmutil
│   ├── rauc/
│   │   ├── files/rauc-ca.cert.pem          # Embedded Root CA public certificate
│   │   ├── files/system.conf               # RAUC slot configuration (A/B mmcblk0p2/p3)
│   │   ├── files/rauc-usb-autoinstall.sh   # Background script checking USB for .raucb bundles
│   │   ├── files/rauc-usb-autoinstall.service # Systemd service for USB auto-update
│   │   └── rauc_%.bbappend                 # Injects config, certificate, and services
│   └── usb-mount/
│       ├── files/usb-mount.sh              # Auto-mount script for FAT32/ext4 USB storage
│       ├── files/usb-mount@.service        # Instantiated systemd service for udev mounts
│       ├── files/99-usb-storage-mount.rules# Udev rule triggering usb-mount@.service
│       └── usb-mount.bb                    # Packaging recipe for automount infrastructure
└── wic/
    └── sdimage-dual-raspberrypi.wks.in     # Dual-slot A/B partition layout definition
```

---

## 4. Operating System Runtime Architecture

```mermaid
flowchart TD
    subgraph Bootloader ["Boot & Update Stage"]
        ROM["Broadcom VideoCore Boot ROM"]
        UBOOT["U-Boot Dual-Slot Bootloader (rpi-u-boot-scr)\nno-net.cfg: CONFIG_NET & network commands disabled\nDev: Interactive serial0,115200 & RAUC echo\nProd: Silent bootloader (CONFIG_BOOTDELAY=-2, silent=1)"]
        SLOT_A["Slot A: /dev/mmcblk0p2 (RO ext4)"]
        SLOT_B["Slot B: /dev/mmcblk0p3 (RO ext4)"]
        ENV["U-Boot Environment (bootcount, upgrade_available)"]
        
        ROM --> UBOOT
        UBOOT <--> ENV
        UBOOT -. Boots Active Slot .-> SLOT_A
        UBOOT -. Boots Active Slot .-> SLOT_B
    end

    subgraph KernelSpace ["Linux Kernel 6.12+ (Hardened)"]
        KCONFIG["Hardened Defconfig (No IP, No Netfilter, No BT, No WiFi, # CONFIG_LOGO is not set)\nCONFIG_NET=y, CONFIG_UNIX=y (AF_UNIX Socket IPC)"]
        DTB["Device Tree Overlays (dwc2 host, no-wifi, no-bt, i2c-rtc,ds3231)"]
        KMOD["nrf52840-hsm-kmod (Out-of-tree Driver, Linux 6.12+ llseek compat)"]
        CMDLINE["Kernel Boot Console Multiplexing\nDev: console=serial0,115200 console=tty1 loglevel=7 debug earlyprintk logo.nologo\nProd: quiet loglevel=0 console=tty1 fsck.mode=skip logo.nologo vt.global_cursor_default=1"]
        SYSCTL["sysctl: kernel.printk = 1 1 1 1"]
        RTC_DRV["HW-084 DS3231 RTC (I2C-1, rtc-ds1307, CONFIG_RTC_HCTOSYS)\nEarly Boot System Clock Sync (<50ms)"]
        
        KMOD --> DEV_NODES["/dev/tty.hsm<ble_address> (AT)\n/dev/tty.hsm<ble_address>-debug (Dev only)"]
        RTC_DRV --> RTC_DEV["/dev/rtc0"]
    end

    subgraph UserSpace ["User Space: piKMS (Read-Only Rootfs + RAM Overlays)"]
        VOLATILE["volatile-storage.service\n(/media tmpfs, /etc overlayfs, persistent /data/etc restore)"]
        INIT["System Init & Login Service\nProd: hostname piKMS, HISTFILE=/dev/null\nDev: hostname piKMS-dev, Bash history enabled"]
        CLEAN_CON["clean-console.service (systemd 10-clean-console.conf: LogLevel=notice, ShowStatus=no)"]
        PAM["PAM & Shadow Subsystem (sp_lstchg=0)\nNative first-login password enforcement via pam_pwquality.so"]
        AUTH_SYNC["hsm-persist-auth.path & service\n(Atomic sync of /etc/{shadow,passwd,group,gshadow} to /data/etc)"]
        WIZARD["Deduplicated Login Wizard (first-login-wizard.sh)\nStep 1: Keyboard layout (loadkeys)\nStep 2: Locale / UTC timezone standard"]
        DATE_PROMPT["RTC-Aware Login Clock Prompt (clock-setup.sh)\nStatus verification, Enter-to-keep, SUID hsm-set-date dual sync"]
        AUTOMOUNT["Automount Manager (usb-mount.sh -> /media/usb-*)"]
        RAUC_SRV["RAUC Update Service (rauc-usb-autoinstall)"]
        GPHSM["/usr/local/bin/gphsm (Canonical CLI / TUI)\nNo hsmutil symlink"]
        
        VOLATILE --> INIT
        CLEAN_CON --> INIT
        INIT --> PAM
        PAM --> AUTH_SYNC
        PAM --> WIZARD
        WIZARD --> DATE_PROMPT
        DATE_PROMPT --> GPHSM
        AUTOMOUNT --> GPHSM
        AUTOMOUNT -. Detects .raucb .-> RAUC_SRV
        RAUC_SRV --> UBOOT
        DEV_NODES --> GPHSM
        RTC_DEV --> DATE_PROMPT
    end

    SLOT_A --> KernelSpace
    SLOT_B --> KernelSpace
    KernelSpace --> UserSpace
```

### 4.1 Partition Layout (Dual-Slot A/B)
The storage media (MicroSD / eMMC) is partitioned into 6 regions using deterministic GPT / MBR volume labels:

| Partition | Device / Label | Filesystem | Mount Point | Description |
| :--- | :--- | :--- | :--- | :--- |
| **P1** | `/dev/mmcblk0p1` | `vfat` | `/boot` | Raspberry Pi firmware files, U-Boot binary, kernel images, and device trees. |
| **P2** | `/dev/mmcblk0p2` | `ext4` | `/` (Slot A) | Read-only System Rootfs Slot A. |
| **P3** | `/dev/mmcblk0p3` | `ext4` | `/` (Slot B) | Read-only System Rootfs Slot B. |
| **P4** | `/dev/mmcblk0p4` | raw / env | — | U-Boot persistent environment redundant blocks (`CONFIG_ENV_IS_IN_MMC`). |
| **P5** | `LABEL=data` | `ext4` | `/data` | Persistent data store (`/data/etc/` credentials, machine-id, RAUC update state). |
| **P6** | `LABEL=homefs` | `ext4` | `/home` | Persistent operator home storage (`/home/hsmutil`, `.bashrc`, `.keymap`, `.wizard_completed`). |
| **RAM** | `tmpfs` | `tmpfs` | `/tmp`, `/run`, `/var/volatile`, `/media` | Volatile working memory discarded on power off. |

---

## 5. Security & Subsystem Implementation Details

### 5.1 Kernel Hardening & Network Elimination
Configured via [`meta-hsm-os/recipes-kernel/linux/files/hardened.cfg`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-kernel/linux/files/hardened.cfg):
- **Wireless Drivers Stripped**: `CONFIG_WIRELESS`, `CONFIG_CFG80211`, `CONFIG_MAC80211`, `CONFIG_BT`, `CONFIG_WLAN`, `CONFIG_RFKILL` are entirely unset.
- **Wired Network Drivers Stripped**: `CONFIG_NET_ETHERNET`, `CONFIG_USB_NET_DRIVERS`, `CONFIG_USB_USBNET`, `CONFIG_USB_NET_SMSC95XX`, `CONFIG_USB_NET_LAN78XX`, `CONFIG_USB_RTL8152` are disabled.
- **Memory Hardening**: `CONFIG_SECURITY=y`, `CONFIG_HARDENED_USERCOPY=y`, `CONFIG_FORTIFY_SOURCE=y`, `CONFIG_STRICT_KERNEL_RWX=y`, `CONFIG_STRICT_MODULE_RWX=y`, `CONFIG_RANDOMIZE_BASE=y`.
- **GPIO Sysfs Disabled**: `CONFIG_GPIO_SYSFS` is unset to prevent userspace manipulation of raw microcontroller pins.

### 5.2 Packet Filter (`nftables`)
Configured via [`meta-hsm-os/recipes-connectivity/nftables/files/nftables.conf`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-connectivity/nftables/files/nftables.conf):
- Flushes rulesets on boot and establishes default `policy drop` across input, forward, and output hooks on the `inet` family.
- Even if a malicious USB device attempts to emulate an Ethernet adapter, all frames are immediately discarded at the netfilter ingress hook.

### 5.3 Deterministic Hardware Driver (`nrf52840-hsm-kmod`)
The dedicated kernel module [`meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/nrf52840_hsm.c):
1. **CDC-ACM Blacklist**: `blacklist cdc_acm` in [`blacklist-cdc-acm.conf`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/blacklist-cdc-acm.conf) ensures the generic Linux ACM driver does not bind to the dongle.
2. **Deterministic Role-Based Device Nodes & Permissions**:
   - Matches USB VID `0x1209` and PID `0x0001`.
   - Reads the hardware BLE MAC address from `udev->serial`.
   - Synthesizes role-based device nodes directly from `iface_num` (eliminating numeric `port_index` suffixes, per [[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038]]):
     - `iface_num >= 2` (HSM AT channel, `cdc_acm_uart1`): `/dev/tty.hsm<ble_address>` in **all** modes (prod and dev).
     - `iface_num < 2` (Zephyr debug console, `cdc_acm_uart0`, when `hsm_dev_mode != 0`): `/dev/tty.hsm<ble_address>-debug` in **development** mode only.
   - Assigns `hsm_class->devnode = hsm_devnode;` (with Linux 6.2+ `const struct device *` guard) setting `*mode = 0660;` in `devtmpfs` so nodes are `crw-rw----` even before `udev` runs (see [[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037]]).
   - [`99-nrf52840-hsm.rules`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/files/99-nrf52840-hsm.rules) uses explicit `ACTION=="add|change", SUBSYSTEM=="nrf52840_hsm"` scoping to apply `GROUP="dialout"`, `MODE="0660"`, and `TAG+="systemd"` (with the legacy `/dev/tty.hsm` convenience symlink removed to prevent duplicate device entries in `gphsm devices`).
3. **Production Port Filtering**:
   - In **Production Mode** (`hsm_dev_mode=0`): Interfaces 0 and 1 (Zephyr debug logger console) are deliberately rejected during USB probe (`return -ENODEV`). Only Interfaces 2 and 3 (HSM AT crypto channel) are bound.
   - In **Development Mode** (`hsm_dev_mode=1`): Both debug console and AT channels are registered.
4. **TTY `ioctl` / `.poll` Compatibility**:
   - `hsm_fops` implements `.unlocked_ioctl` (`hsm_ioctl`) handling `TCGETS`, `TCSETS`, `TCSETSW`, `TCSETSF`, `TIOCMGET`, `TIOCMSET`, `TIOCMBIS`, `TIOCMBIC`, `TIOCEXCL`, `TIOCNXCL`, `TCFLSH`, `TCSBRK`, and `FIONREAD` with `port->lock` synchronization and `copy_from_user`/`copy_to_user` `-EFAULT` checks, plus `.poll` (`hsm_poll`) returning `EPOLLIN | EPOLLRDNORM | EPOLLOUT | EPOLLWRNORM` when connected or `EPOLLERR | EPOLLHUP` on disconnect, enabling standard serial libraries (`go.bug.st/serial`) to operate without `ENOTTY` (see [[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037]]).
5. **Linux 6.12+ Compatibility & Recipe Modernization**:
   - `file_operations.llseek` assignment is guarded via `#if LINUX_VERSION_CODE < KERNEL_VERSION(6, 12, 0)` because Linux 6.12+ removed `noop_llseek` (defaulting `NULL` to `no_llseek`).
   - Recipe [`nrf52840-hsm-kmod.bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/nrf52840-hsm-kmod/nrf52840-hsm-kmod.bb) migrated from legacy `${WORKDIR}` to `${UNPACKDIR}` per Yocto Project 6.1 (`blacksail`) standards.

### 5.4 Volatile Storage & RAM Overlays
Implemented via [`meta-hsm-os/recipes-core/volatile-storage/files/hsm-setup-volatile.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-core/volatile-storage/files/hsm-setup-volatile.sh):
1. **RAM Mount for `/media`**: Mounts `tmpfs` on `/media` to host USB partition mount points without modifying the underlying rootfs.
2. **RAM Overlayfs for `/etc`**: Mounts an `overlayfs` on `/etc` (`lowerdir=/etc,upperdir=/run/overlay/etc-upper,workdir=/run/overlay/etc-work`). This allows the operator to execute `passwd` to modify passwords in `/etc/shadow` in volatile RAM without mutating the immutable disk image.
3. **Ephemeral `/home/hsmutil`**: Mounts `tmpfs` with mode `0750` for user `hsmutil` and copies skeleton files from `/etc/skel`. Cryptographic working files are discarded when powered down.

### 5.5 Silent Journald Logging
Implemented via [`meta-hsm-os/recipes-core/systemd-journald-airgap/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-core/systemd-journald-airgap/):
- **Production (`journald-prod.conf`)**:
  ```ini
  [Journal]
  Storage=none
  ForwardToSyslog=no
  ForwardToKMsg=no
  ForwardToConsole=no
  ```
  Prevents memory exhaustion, disk wear, and sensitive cryptographic material leakage into system journals.
- **Development (`journald-dev.conf`)**:
  ```ini
  [Journal]
  Storage=volatile
  ForwardToSyslog=no
  ForwardToKMsg=no
  ForwardToConsole=no
  RuntimeMaxUse=64M
  ```

### 5.6 User Management, Authentication & Password Security Policy
Configured via [`recipes-core/users/hsmutil-user.bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-core/users/hsmutil-user.bb), [`recipes-extended/shadow/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-extended/shadow/), [`recipes-extended/libpwquality/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-extended/libpwquality/), and [`recipes-core/init-wizard/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-core/init-wizard/):
- **User `hsmutil`**: Standard unprivileged operator belonging to `users`, `dialout`, `tty`, and `storage`. Initial default password set to `password` (SHA-512 crypt hash `$6$saltsalt$qFmFH.bQmmtXzyBY0s9v7Oicd2z4XSIecDzlB5KiA2/jctKu9YterLp8wwnSq.qc.eoxqOmSuNp2xS0ktL3nh/`).
- **Superuser Security**: In production (`hsm-image-prod.bb`), `extrausers` executes `usermod -L root;` locking the root password. In development (`hsm-image-dev.bb`), root password is set to `root`.
- **System-Wide PAM `pam_pwquality` Enforcement**:
  - Distro feature `pam` enabled in `kas-project.yml`.
  - `/etc/security/pwquality.conf` and `/etc/pam.d/common-password` enforce:
    - Minimum length 10 (`minlen = 10`)
    - At least 1 digit, 1 uppercase, 1 special char (`dcredit = -1`, `ucredit = -1`, `ocredit = -1`)
    - No adjacent repeated identical characters (`maxrepeat = 1`, rejects `aa`, `11`)
    - No monotonic 3-character sequences (`maxsequence = 2`, rejects `abc`, `123`, `cba`)
    - Strict enforcement for root (`enforce_for_root`)
- **90-Day Password Expiration Policy & Native PAM First-Login Enforcement**:
  - `/etc/login.defs` sets `PASS_MAX_DAYS 90`.
  - In `recipes-core/users/hsmutil-user.bb`, `pkg_postinst` sets `sp_lstchg = 0` in `/etc/shadow` (`sed -i 's/^hsmutil:\([^:]*\):[^:]*:/hsmutil:\1:0:/' "$D/etc/shadow"`).
  - On first boot, Linux PAM natively intercepts the login before shell startup, requiring immediate password rotation enforced by `pam_pwquality.so` (see [[Architecture/Decisions/ADR-0024 - Native Shadow PAM Password Expiration vs First-Login Wizard Deduplication|ADR-0024]]).
- **Deduplicated First-Login Wizard (`first-login-wizard.sh`)**:
  - Triggers on console login via `/etc/profile.d/hsm-login.sh` only after successful PAM authentication and password rotation.
  - Checks for marker file `~/.wizard_completed`.
  - All duplicate bash password loops have been eliminated (see [[Architecture/Decisions/ADR-0024 - Native Shadow PAM Password Expiration vs First-Login Wizard Deduplication|ADR-0024]]).
  - Starts cleanly at **Step 1: Keyboard Layout Selection** (US, FR, DE, UK, fr_CH, sg) using `loadkeys` and persists selection to `~/.keymap`.
  - Proceeds to **Step 2: Locale & Timezone Confirmation**, exporting standard UTC timezone (`export TZ=UTC`) and writing `~/.wizard_completed`.
- **RTC-Aware Login Clock Calibration (`clock-setup.sh` & `hsm-set-date.c`)**:
  - The appliance integrates the **HW-084 (Maxim DS3231SN)** hardware RTC module over hardware I2C-1 (Pins 1, 3, 5, 9), enabling kernel-level early-boot synchronization via `CONFIG_RTC_DRV_DS1307=y` and `CONFIG_RTC_HCTOSYS=y` (see [[Architecture/Decisions/ADR-0021 - Hardware I2C-1 Bus Mapping for HW-084 DS3231 RTC Module|ADR-0021]]).
  - On console login (`/etc/profile.d/hsm-login.sh`), `clock-setup.sh` verifies `/dev/rtc0` health via `hwclock -u -r` (see [[Architecture/Decisions/ADR-0022 - RTC-Aware Informational Login Prompt with Transactional Hardware Clock Sync|ADR-0022]]).
  - If the RTC is healthy, it displays a status confirmation (`Hardware RTC detected (/dev/rtc0): active and synchronized`) and prompts `Enter current UTC date/time [YYYY-MM-DD HH:MM:SS] (or Enter to keep): `.
  - Pressing `[Enter]` retains the hardware-synchronized clock with zero typing overhead.
  - If a manual timestamp is supplied, the setuid root helper `/usr/local/bin/hsm-set-date` (mode `4755`) validates the syntax, updates kernel system time via `settimeofday()`, and atomically writes back to the DS3231 hardware registers via `ioctl(RTC_SET_TIME)`.
  - Detailed architecture: see [[Architecture/08 - Air-Gapped Time Synchronization and Hardware RTC Architecture|08 - Air-Gapped Time Synchronization and Hardware RTC Architecture]].

### 5.7 USB Mass Storage Automount & Auto-Update
Implemented in [`meta-hsm-os/recipes-support/usb-mount/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/meta-hsm-os/recipes-support/usb-mount/):
- Udev detects partition insertions and instantiates `usb-mount@<dev>.service`.
- Mounts FAT32 or ext4 filesystem under `/media/usb-<devname>` with ownership `hsmutil:storage` and mode `0770`.
- **Automatic RAUC Ingestion**: If any `*.raucb` file is present in the root directory of the mounted drive, `usb-mount.sh` automatically launches `rauc-usb-autoinstall.service`.

### 5.8 Bootloader Hardening, Network Elimination & Clean Console
Configured via [`recipes-bsp/bootfiles/rpi-cmdline.bbappend`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-bsp/bootfiles/rpi-cmdline.bbappend), [`recipes-bsp/u-boot/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-bsp/u-boot/), [`recipes-bsp/rpi-u-boot-scr/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-bsp/rpi-u-boot-scr/), and [`recipes-core/clean-console/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-core/clean-console/):
1. **Complete U-Boot Network Subsystem Deactivation**:
   - In [`recipes-bsp/u-boot/files/no-net.cfg`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-bsp/u-boot/files/no-net.cfg), all network drivers, sockets, and commands (`CONFIG_NET`, `CONFIG_CMD_DHCP`, `CONFIG_CMD_PING`, `CONFIG_CMD_TFTPBOOT`, `CONFIG_CMD_NFS`, `CONFIG_NETDEVICES`) are completely compiled out of U-Boot (see [[Architecture/Decisions/ADR-0025 - Complete U-Boot Network Subsystem Deactivation in Air-Gapped Appliance|ADR-0025]]).
   - Enforces the zero-network physical air-gap invariant continuously across all bootloader stages.
2. **Framebuffer Boot Logo & Splash Suppression**:
   - Linux kernel defconfig fragment `hardened.cfg` unsets `# CONFIG_LOGO is not set` (and all CLUT/mono variants).
   - Boot arguments in `rpi-cmdline.bbappend` inject `logo.nologo vt.global_cursor_default=1` across both dev and prod images (see [[Architecture/Decisions/ADR-0026 - HDMI Console Noise Suppression and Log Level Hardening|ADR-0026]]).
   - Raspberry Pi firmware config maintains `disable_splash=1` and `DISABLE_RPI_BOOT_LOGO = "1"`.
3. **Clean Console Hardening (`clean-console.bb`)**:
   - Installs `/etc/systemd/system.conf.d/10-clean-console.conf` specifying `LogLevel=notice`, `LogTarget=journal`, `LogColor=no`, and `ShowStatus=no` to eliminate systemd service startup chatter and watchdog popups on `tty1`.
   - Installs `/etc/sysctl.d/20-quiet-console.conf` enforcing `kernel.printk = 1 1 1 1` (allowing only emergency kernel panics to reach the screen).
   - Production kernel cmdline enforces `quiet loglevel=0 console=tty1 fsck.mode=skip vt.global_cursor_default=1 logo.nologo`.
4. **Kernel Boot Console Multiplexing**:
   - `meta-raspberrypi` builds `/boot/cmdline.txt` purely from `CMDLINE` variables, ignoring BitBake `APPEND`.
   - `rpi-cmdline.bbappend` specializes `CMDLINE` based on `HSM_DEV_MODE`:
     - **Development (`HSM_DEV_MODE="1"`)**: `CMDLINE_DEV = "console=serial0,115200 console=tty1 loglevel=7 debug earlyprintk logo.nologo vt.global_cursor_default=1"`. Kernel `printk` broadcasts to both the physical HDMI monitor (`tty1`) and UART serial console (`serial0`), attaching `/dev/console` to the foreground monitor (`tty1`).
     - **Production (`HSM_DEV_MODE="0"`)**: `CMDLINE_PROD = "quiet loglevel=0 console=tty1 fsck.mode=skip vt.global_cursor_default=1 logo.nologo"`. Suppresses UART output completely and silences HDMI boot logs.
5. **U-Boot Hardening & Non-Interactivity**:
   - Production images include [`silent-boot.cfg`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-bsp/u-boot/files/silent-boot.cfg) via `u-boot_%.bbappend`: sets `CONFIG_BOOTDELAY=-2` (disabling autoboot abort window), `CONFIG_SILENT_CONSOLE=y`, `CONFIG_SYS_DEVICE_NULLDEV=y`, and `CONFIG_SILENT_U_BOOT_ONLY=y`.
   - In production, `rpi-u-boot-scr.bbappend` injects `setenv silent 1` and replaces verbose `echo` statements in `boot.cmd.in` with `#` comments, ensuring zero diagnostic emission over serial lines.
   - Development images retain `CONFIG_BOOTDELAY=2` and diagnostic RAUC slot echo messages.

### 5.9 Automated Security Configuration & Validator Verification
The repository provides standalone test suites in [`scripts/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/scripts/):
1. **Password Complexity Validator Suite** ([`scripts/test-password-validator.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/scripts/test-password-validator.sh)):
   - Evaluates 14 test cases covering minimum length, uppercase, digits, symbols, adjacent identical repetitions (`maxrepeat=1`), and monotonic sequential characters (`maxsequence=2`).
2. **Security Configuration Verifier** ([`scripts/verify-security-configs.sh`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/rpi-z2w-yocto-hsm/scripts/verify-security-configs.sh)):
   - Runs 19 automated assertions validating `kas-dev.yml`, `kas-prod.yml`, `kas-project.yml`, `rpi-cmdline.bbappend`, `silent-boot.cfg`, `squashfs.cfg`, `rpi-u-boot-scr.bbappend`, `hsmutil-user.bb`, `shadow_%.bbappend`, and `libpwquality_%.bbappend`.

### 5.10 Yocto 6.1 (Blacksail) Modernization & Build Lifecycle Automation
1. **Manifest Deprecation Purge**:
   - In [`kas-project.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/kas-project.yml), deprecated Yocto variables are replaced with strict override syntax:
     - `DISTRO_FEATURES_OPTED_OUT += "sysvinit"` &rarr; `DISTRO_FEATURES:remove = "sysvinit"`
     - `MACHINE_FEATURES_OPTED_OUT += "bluetooth wifi"` &rarr; `MACHINE_FEATURES:remove = "bluetooth wifi"`
   - BitBake tracking aligned to branch `2.20` and core layers to `blacksail`.
   - Forward compatibility overrides declared for upstream master layers:
     ```bitbake
     LAYERSERIES_COMPAT_raspberrypi:append = " blacksail"
     LAYERSERIES_COMPAT_rauc:append = " blacksail"
     ```
2. **BitBake 2.20 UNPACKDIR Compliance**:
   - All recipes across `meta-hsm-os` strictly utilize `${UNPACKDIR}` for local `file://` sources, isolating source extraction from the build directory (`${B}` / `${S}`).
3. **Workspace Distclean Automation**:
   - The sub-repository [`Makefile`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/Makefile) provides `make distclean`, which atomically removes `build/`, `downloads/`, `sstate-cache/`, checked-out Kas layer repositories, and forcefully removes the container volume `rpi_yocto_hsm_tmp` via `$(CONTAINER_ENGINE) volume rm -f` (see [[Architecture/Decisions/ADR-0023 - Container Volume and Workspace Cache Purging during Distclean|ADR-0023]]).
   - Cascaded from root [`Makefile`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/Makefile) via `make yocto-distclean` and root `make distclean` (see [[Architecture/Build Lifecycle and Workspace Clean Routines|Build Lifecycle and Workspace Clean Routines]]).

### 5.11 Appliance Identity, Session History Suppression & Canonical CLI Packaging
Configured via [`kas-project.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/kas-project.yml), [`meta-hsm-os/recipes-core/init-wizard/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-core/init-wizard/), and [`meta-hsm-os/recipes-support/gphsm/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-support/gphsm/):
1. **Environment-Conditioned Hostnames (`piKMS` vs `piKMS-dev`)**:
   - Production appliances built via `hsm-image-prod.bb` configure:
     ```bitbake
     hostname:pn-base-files = "piKMS"
     ```
   - Development appliances built via `hsm-image-dev.bb` override the hostname:
     ```bitbake
     hostname:pn-base-files = "piKMS-dev"
     ```
   - Eliminates operational ambiguity at the console prompt (`hsmutil@piKMS:~$` vs `hsmutil@piKMS-dev:~$`) and in `/etc/hosts` (see [[Architecture/Decisions/ADR-0029 - Production Session History Suppression and Environment-Conditioned Hostnames|ADR-0029]]).
2. **Production Session History Suppression**:
   - In production builds (`HSM_DEV_MODE=0`), `init-wizard.bb` installs `/etc/profile.d/99-hsm-history.sh`:
     ```bash
     export HISTFILE=/dev/null
     export HISTSIZE=0
     export HISTFILESIZE=0
     set +o history 2>/dev/null || true
     ```
   - Prevents forensic persistence of sensitive cryptographic parameters, key IDs, or PIN entries in memory or on disk.
   - Development builds (`HSM_DEV_MODE=1`) omit this profile, preserving standard interactive bash history for developer agility (see [[Architecture/Decisions/ADR-0029 - Production Session History Suppression and Environment-Conditioned Hostnames|ADR-0029]]).
3. **Canonical CLI Packaging (`gphsm`), `BuildMode` Wiring & Symlink Deprecation**:
   - Recipe [`recipes-support/gphsm/gphsm.bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-support/gphsm/gphsm.bb) packages `/usr/local/bin/gphsm` as the sole canonical management executable.
   - The transitional `/usr/local/bin/hsmutil` symlink and BitBake `RPROVIDES` aliases have been permanently eliminated (see [[Architecture/Decisions/ADR-0031 - gphsm Packaging Lifecycle and Complete Deprecation of hsmutil Symlink|ADR-0031]]).
   - Maps `HSM_DEV_MODE` (`"0"` &rarr; `prod`, `"1"` &rarr; `debug`) to `-X github.com/gpfister/nrf52840-hsm-cli/internal/version.BuildMode=${BUILD_MODE}` during `do_compile()` (with fallback to prebuilt `gphsm-arm64`), conditioning `gphsm devices` output to compact single-line format in production and verbose multi-line metadata in debug builds (see [[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038]]).
4. **Operator Account Preservation**:
   - The primary appliance operator user account remains `hsmutil:users` with home directory `/home/hsmutil`, preserving existing automated provisioning, auto-login hooks, and credential setups while adopting modern binary tooling.

### 5.12 Complete Kernel Network Protocol Stripping
Configured via [`recipes-kernel/linux/files/hardened.cfg`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-kernel/linux/files/hardened.cfg) and [`recipes-core/images/hsm-image-base.bb`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-core/images/hsm-image-base.bb):
1. **Elimination of IP Protocol Families (`PF_INET`, `PF_INET6`)**:
   - The kernel defconfig fragment completely unsets `# CONFIG_INET is not set` and `# CONFIG_IPV6 is not set`.
   - Kernel initialization registers zero IP protocols; calling `socket(AF_INET, ...)` or `socket(AF_INET6, ...)` unconditionally returns `EAFNOSUPPORT` (see [[Architecture/Decisions/ADR-0028 - Complete Kernel Network Protocol Stripping|ADR-0028]]).
2. **Netfilter Subsystem Deactivation**:
   - Disables all packet filtering infrastructure (`# CONFIG_NETFILTER is not set`, `# CONFIG_NF_TABLES is not set`).
   - Purges user-space `nftables` and `nftables-rules` from `IMAGE_INSTALL` in `hsm-image-base.bb`, as dead firewall services are obsolete without IP stacks.
3. **Preservation of Local Socket IPC**:
   - Retains `CONFIG_NET=y` and `CONFIG_UNIX=y` to ensure `systemd`, `udev`, and local D-Bus IPC operate without regression over `AF_UNIX` domain sockets.

### 5.13 Sub-Repository Workspace Encapsulation
Configured via [`kas-project.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/kas-project.yml) and [`Makefile`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/Makefile):
1. **Encapsulated Layer Clones & Caches**:
   - Reconfigures Kas repository paths to clone all upstream layers (`openembedded-core`, `bitbake`, `meta-yocto`, `meta-openembedded`, `meta-raspberrypi`, `meta-rauc`) into `build/repos/<repo-name>`.
   - Places downloads in `build/downloads/` and shared state cache in `build/sstate-cache/`.
   - The sub-repository root contains zero external clones or cache folders, ensuring a clean `git status` (see [[Architecture/Decisions/ADR-0030 - Sub-Repository Workspace Cleanliness via Encapsulated Build Directory|ADR-0030]]).
2. **Atomic Cleanup Semantics**:
   - `make clean` purges `build/tmp/` compilation outputs while preserving cached archives and layer checkouts.
   - `make distclean` executes `rm -rf build/` and purges the Docker volume `rpi_yocto_hsm_tmp`, returning the sub-repository to a clean-slate state.

### 5.14 Targeted Authentication & Account State Persistence
Configured via [`meta-hsm-os/recipes-core/base-files/files/fstab`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-core/base-files/files/fstab) and [`meta-hsm-os/recipes-core/volatile-storage/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/meta-hsm-os/recipes-core/volatile-storage/):
1. **Ephemeral `/etc` OverlayFS & Targeted Vault**:
   - `/etc` remains an ephemeral RAM-only tmpfs overlay (`lowerdir=/etc,upperdir=/run/overlay/etc-upper,workdir=/run/overlay/etc-work`), guaranteeing that system configuration files remain immutable and never drift across RAUC A/B upgrades (see [[Architecture/Decisions/ADR-0032 - Targeted Authentication State Persistence to data-etc with Ephemeral etc OverlayFS|ADR-0032]]).
   - Dedicated directory `/data/etc` (mode `0700`, owner `root:root`) on persistent partition `LABEL=data` stores only the 4 canonical authentication databases: `shadow`, `passwd`, `group`, and `gshadow`.
2. **Early Boot Seeding & Restoration (`hsm-setup-volatile.sh`)**:
   - **First Boot**: If `/data/etc/shadow` is missing or 0 bytes, seeds `/data/etc/` from the read-only rootfs template with strict permissions (`0400 root:shadow` for shadow/gshadow, `0644 root:root` for passwd/group).
   - **Subsequent Boots**: Restores `/data/etc/{shadow,passwd,group,gshadow}` into `/run/overlay/etc-upper` before PAM or login services start, restoring valid `sp_lstchg` password age and avoiding repetitive first-login prompts.
   - **Corruption Fallback**: If persistent files are truncated or corrupt, falls back safely to the clean rootfs template and logs an alert to prevent console lockout.
3. **Real-Time Atomic Synchronization (`hsm-sync-auth.sh`)**:
   - Systemd path unit `hsm-persist-auth.path` monitors file modification events (`PathModified`) on `/etc/{shadow,passwd,group,gshadow}`.
   - Activates oneshot service `hsm-persist-auth.service` executing `/usr/local/bin/hsm-sync-auth.sh` (see [[Architecture/Decisions/ADR-0033 - Real-Time Atomic Credential Synchronization and Reboot-Shutdown Flushes|ADR-0033]]).
   - **Atomic Pipeline**: Stages writes to `.<file>.tmp.$$`, sets permissions, creates `.bak` backup of destination, performs POSIX `mv -f` atomic rename, and invokes `sync` to immediately commit dirty blocks to flash.
4. **Shutdown & Reboot Pre-Unmount Flush**:
   - `hsm-persist-auth.service` declares `Conflicts=shutdown.target` and `ExecStop=/usr/local/bin/hsm-sync-auth.sh`.
   - On system halt, poweroff, or reboot, systemd executes `ExecStop`, guaranteeing that all pending in-memory credential changes are committed to disk before `/data` is unmounted.
5. **Persistent Home Directory Retention**:
   - Checks `mountpoint -q /home` (mounted from `LABEL=homefs`). If mounted, skips ephemeral tmpfs mounting on `/home/hsmutil`, preserving operator dotfiles (`.bashrc`, `.keymap`, `.wizard_completed`).

---

## 6. Production vs Development Matrix

| Dimension | Specification | Production (`prod`) | Development (`dev`) |
| :--- | :--- | :--- | :--- |
| **Target Image** | BitBake Recipe | `hsm-image-prod` | `hsm-image-dev` |
| **Kas Overlay** | Configuration File | `kas-prod.yml` | `kas-dev.yml` |
| **System Hostname** | Network & Prompt Identity | `piKMS` (`hsmutil@piKMS:~$`) | `piKMS-dev` (`hsmutil@piKMS-dev:~$`) |
| **Filesystem** | Root Filesystem Type | Strict read-only `ext4` / `squashfs` | Read-only `ext4` with writable `overlayfs` |
| **Volatile State** | RAM Overlays | `/media` tmpfs, `/etc` overlayfs, `/home` tmpfs | Same |
| **Shell History** | Bash Command History | Completely disabled (`HISTFILE=/dev/null`, `HISTSIZE=0`, `set +o history`) | Enabled (`~/.bash_history` standard retention) |
| **Kernel IP Stacks** | Protocol Families | Stripped (`# CONFIG_INET is not set`, `# CONFIG_IPV6 is not set`) | Same (strict air-gap enforced) |
| **Socket IPC** | Local Domain Sockets | Enabled (`CONFIG_NET=y`, `CONFIG_UNIX=y`) | Enabled (`CONFIG_NET=y`, `CONFIG_UNIX=y`) |
| **Firewall / Netfilter** | Packet Filter Rules | Obsolete / Absent (`nftables` pruned) | Obsolete / Absent (`nftables` pruned) |
| **Superuser Access** | Root Account | Account locked (`usermod -L root`) | Password `root`, login permitted |
| **`hsmutil` User** | Escalation Privilege | Standard unprivileged operator, no `sudo` | Sudoer with `NOPASSWD: ALL` |
| **Clock Setup** | Timestamp Sync Helper | Setuid root `hsm-set-date` helper | Setuid `hsm-set-date` or `sudo date` |
| **Logging** | Syslog / Journald / Dmesg | Disabled (`Storage=none`, silent console) | Active in RAM (`Storage=volatile`, 64M) |
| **Dongle Port Binding** | Serial Node Exposure | Only AT command port `/dev/tty.hsm<ble>` | AT command port `/dev/tty.hsm<ble>` and debug console `/dev/tty.hsm<ble>-debug` |
| **U-Boot Interactivity** | Autoboot Wait & Abort | Non-interactive (`CONFIG_BOOTDELAY=-2`, abort disabled) | Interactive prompt (`CONFIG_BOOTDELAY=2`, abort enabled) |
| **U-Boot Console Output** | Bootloader Serial Output | Completely silent (`CONFIG_SILENT_CONSOLE=y`, `silent=1`) | Diagnostic banners & RAUC slot `echo` messages |
| **Kernel Log Visibility** | Early Boot Console Sinks | Silent monitor (`console=tty1 quiet loglevel=0 fsck.mode=skip`) | Multiplexed (`console=serial0,115200 console=tty1 loglevel=7 debug earlyprintk`) |
| **Password Policy** | Initial Password & Expiration | Initial `password`, `pam_pwquality` enforced, 90-day max age | Same (`password`, `pam_pwquality`, 90-day max age) |
| **Application Tooling** | Management CLI | `/usr/local/bin/gphsm` (`BuildMode=prod`, no symlinks) | `/usr/local/bin/gphsm` (`BuildMode=debug`, no symlinks) |
| **Remote Terminal** | SSH (`sshd` / `dropbear`) | Completely absent | Completely absent |

---

## 7. Offline RAUC A/B Firmware Update Protocol

Updates are distributed exclusively as cryptographically signed `.raucb` bundles delivered via physical USB drives.

```mermaid
sequenceDiagram
    autonumber
    participant Op as Cryptographic Operator
    participant USB as USB Mass Storage Drive
    participant Daemon as RAUC Autoinstall Daemon
    participant RAUC as RAUC Core Engine
    participant Boot as U-Boot Environment
    
    Op->>USB: Copies update.raucb onto FAT32/ext4 drive
    Op->>Appliance: Inserts USB drive into Waveshare USB HAT (B)
    Appliance->>Daemon: udev detects block device, triggers mount
    Daemon->>RAUC: rauc install /media/usb-sda1/update.raucb
    Note over RAUC: Reads embedded rauc-ca.cert.pem
    RAUC->>RAUC: Verifies x509 signature of CMS manifest
    alt Signature Invalid / Untrusted
        RAUC-->>Daemon: Signature verification failed
        Daemon-->>Op: Red Error Flash / Abort installation
    else Signature Valid
        RAUC->>RAUC: Identifies inactive partition slot (e.g., Slot B)
        RAUC->>InactiveSlot: Streams rootfs image into inactive partition
        RAUC->>Boot: Sets U-Boot flags (upgrade_available=1, BOOT_ORDER="B A")
        RAUC-->>Daemon: Install success
        Daemon-->>Op: Prompts operator: "Update Complete. Please reboot."
    end
    Op->>Appliance: Reboots appliance (sudo reboot or power-cycle)
    Boot->>InactiveSlot: U-Boot boots into new Slot B
    alt Boot Successful
        InactiveSlot->>RAUC: rauc status mark-good
        RAUC->>Boot: Clears upgrade_available flag, locks Slot B as primary
    else Boot Fails (Watchdog Timeout)
        Boot->>ActiveSlot: U-Boot boot counter decrements, falls back to Slot A
    end
```

### 7.1 Declarative Bundle Generation & Validation (`kas-bundle.yml`)
To build signed RAUC bundles, the workspace employs a declarative Kas configuration ([`kas-bundle.yml`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi/kas-bundle.yml)) per [[Architecture/Decisions/ADR-0035 - Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification|ADR-0035]]:
- **Target Specification**: Explicitly declares `target: update-bundle`, instructing BitBake to build `update-bundle.bb` via default task `build` rather than attempting an invalid task override on the rootfs image.
- **Hardening Inheritance**: Includes `kas-prod.yml` to automatically inherit production hardening flags, read-only rootfs rules, and RAUC key variables (`RAUC_KEYRING_FILE`, `RAUC_KEY_FILE`, `RAUC_CERT_FILE`).
- **Fail-Fast Shell Execution**: `scripts/create-rauc-bundle.sh` enforces `set -euo pipefail` and validates the emission of `.raucb` files in `build/deploy/images/${MACHINE}/`, failing immediately with non-zero exit codes upon any BitBake error.

---

## 8. Subsystem Integration & Cross-References

- **Hardware Hub Integration**: [[Hardware/Waveshare USB HAT (B) Integration|Waveshare USB HAT (B) Integration Specification]]
- **Hardware RTC Integration**: [[Hardware/HW-084 DS3231 Real-Time Clock Module|HW-084 DS3231 Real-Time Clock Module]]
- **Dongle Hardware**: [[Hardware/nRF52840 Dongle PCA10059|nRF52840 Dongle PCA10059 Specification]]
- **Dongle USB Interfaces**: [[Architecture/USB Composite Stack|USB Composite Stack Architecture]]
- **Time Synchronization Architecture**: [[Architecture/08 - Air-Gapped Time Synchronization and Hardware RTC Architecture|08 - Air-Gapped Time Synchronization and Hardware RTC Architecture]]
- **Build Lifecycle & Clean Routines**: [[Architecture/Build Lifecycle and Workspace Clean Routines|Build Lifecycle and Workspace Clean Routines]]
- **Dongle Serial Identification**: [[Architecture/Decisions/ADR-0001 - Hardware BLE Address for Deterministic USB Serial Number|ADR-0001: BLE Address Serial Number]]
- **Host Port Targeting**: [[Architecture/Decisions/ADR-0003 - Host Port Discovery and Serial Targeting Strategy|ADR-0003: Host Port Discovery]]
- **Disk Image `.img` Output Strategy**: [[Architecture/Decisions/ADR-0005 - Custom BitBake img Image Type via WIC Rename|ADR-0005: Custom BitBake img Image Type via WIC Rename]]
- **Yocto 6.1 Layer Decomposition**: [[Architecture/Decisions/ADR-0007 - Decompose Poky into openembedded-core meta-yocto and bitbake|ADR-0007: Decompose Poky into openembedded-core, meta-yocto and bitbake]]
- **Internalized RAUC A/B Integration**: [[Architecture/Decisions/ADR-0008 - Internalize RPi RAUC Integration into meta-hsm-os|ADR-0008: Internalize RPi RAUC Integration into meta-hsm-os]]
- **Kernel Driver llseek Guard & UNPACKDIR Migration**: [[Architecture/Decisions/ADR-0009 - Kernel Driver llseek Version Guard and UNPACKDIR Migration|ADR-0009: Kernel Driver llseek Version Guard and UNPACKDIR Migration]]
- **Kernel Boot Console Multiplexing**: [[Architecture/Decisions/ADR-0010 - Kernel Boot Console Multiplexing and Command Line Specialization|ADR-0010: Kernel Boot Console Multiplexing & Command Line Specialization]]
- **Silent Non-Interactive U-Boot Bootloader**: [[Architecture/Decisions/ADR-0011 - Silent Non-Interactive U-Boot Bootloader Hardening|ADR-0011: Silent Non-Interactive U-Boot Bootloader Hardening]]
- **PAM Password Complexity & Expiration Policy**: [[Architecture/Decisions/ADR-0012 - PAM pwquality Password Complexity and Expiration Policy|ADR-0012: PAM pwquality Password Complexity & Expiration Policy]]
- **Hardware I2C-1 Bus Mapping for RTC**: [[Architecture/Decisions/ADR-0021 - Hardware I2C-1 Bus Mapping for HW-084 DS3231 RTC Module|ADR-0021: Hardware I2C-1 Bus Mapping for HW-084 DS3231 RTC Module]]
- **RTC-Aware Informational Login Prompt**: [[Architecture/Decisions/ADR-0022 - RTC-Aware Informational Login Prompt with Transactional Hardware Clock Sync|ADR-0022: RTC-Aware Informational Login Prompt with Transactional Hardware Clock Sync]]
- **Container Volume and Workspace Distclean**: [[Architecture/Decisions/ADR-0023 - Container Volume and Workspace Cache Purging during Distclean|ADR-0023: Container Volume and Workspace Cache Purging during Distclean]]
- **Native Shadow PAM Password Expiration**: [[Architecture/Decisions/ADR-0024 - Native Shadow PAM Password Expiration vs First-Login Wizard Deduplication|ADR-0024: Native Shadow PAM Password Expiration vs First-Login Wizard Deduplication]]
- **Complete U-Boot Network Subsystem Deactivation**: [[Architecture/Decisions/ADR-0025 - Complete U-Boot Network Subsystem Deactivation in Air-Gapped Appliance|ADR-0025: Complete U-Boot Network Subsystem Deactivation in Air-Gapped Appliance]]
- **HDMI Console Noise Suppression & Log Level Hardening**: [[Architecture/Decisions/ADR-0026 - HDMI Console Noise Suppression and Log Level Hardening|ADR-0026: HDMI Console Noise Suppression and Log Level Hardening]]
- **Appliance Identity & CLI Packaging Alignment**: [[Architecture/Decisions/ADR-0027 - Appliance Identity Standardization to piKMS and CLI Packaging Alignment to gphsm|ADR-0027: Appliance Identity Standardization to piKMS and CLI Packaging Alignment to gphsm]]
- **Complete Kernel Network Protocol Stripping**: [[Architecture/Decisions/ADR-0028 - Complete Kernel Network Protocol Stripping|ADR-0028: Complete Kernel Network Protocol Stripping (Elimination of PF_INET and PF_INET6)]]
- **Production Session History Suppression & Environment Hostnames**: [[Architecture/Decisions/ADR-0029 - Production Session History Suppression and Environment-Conditioned Hostnames|ADR-0029: Production Session History Suppression and Environment-Conditioned Hostnames]]
- **Sub-Repository Workspace Cleanliness via Encapsulated Build Directory**: [[Architecture/Decisions/ADR-0030 - Sub-Repository Workspace Cleanliness via Encapsulated Build Directory|ADR-0030: Sub-Repository Workspace Cleanliness via Encapsulated Build Directory]]
- **gphsm Packaging Lifecycle & Complete Deprecation of hsmutil Symlink**: [[Architecture/Decisions/ADR-0031 - gphsm Packaging Lifecycle and Complete Deprecation of hsmutil Symlink|ADR-0031: gphsm Packaging Lifecycle and Complete Deprecation of hsmutil Symlink]]
- **Targeted Authentication State Persistence**: [[Architecture/Decisions/ADR-0032 - Targeted Authentication State Persistence to data-etc with Ephemeral etc OverlayFS|ADR-0032: Targeted Authentication State Persistence to /data/etc with Ephemeral /etc OverlayFS]]
- **Real-Time Atomic Credential Synchronization**: [[Architecture/Decisions/ADR-0033 - Real-Time Atomic Credential Synchronization and Reboot-Shutdown Flushes|ADR-0033: Real-Time Atomic Credential Synchronization and Reboot/Shutdown Flushes]]
- **Declarative Kas Bundle Target Configuration & Strict Verification**: [[Architecture/Decisions/ADR-0035 - Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification|ADR-0035: Declarative Kas Bundle Target Configuration and Strict RAUC Packaging Verification]]
- **Kernel Devnode Permissions, Scoped Udev Rules, and Raw Serial Fallback**: [[Architecture/Decisions/ADR-0037 - Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback|ADR-0037: Kernel Devnode Permissions, Scoped Udev Rules, and Raw Character-Device Serial Fallback]]
- **Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod/Debug CLI BuildMode**: [[Architecture/Decisions/ADR-0038 - Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode|ADR-0038: Role-Based tty.hsm Naming, Symlink Removal, Discovery Hardening, and Prod-Debug CLI BuildMode]]
- **Feature Specification (tty.hsm Naming & `gphsm devices` Output)**: [[features/fix-tty-hsm-naming-and-devices-output|Feature: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]
- **Feature Specification (tty.hsm Permissions & Raw-Device TTY Compat)**: [[features/fix-tty-hsm-permissions-raw-serial|Feature: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]
- **Feature Specification (Bundle Target & Verification)**: [[features/yocto-bundle-task-target|Feature: Declarative Kas Bundle Target Configuration & Strict RAUC Packaging Verification]]
- **Feature Specification (Persistent Auth State)**: [[features/yocto-persist-auth-state|Feature: Persistent Authentication & User Account State Across Reboots]]
- **Feature Specification (Network Strip & Clean Layout)**: [[features/yocto-network-strip-clean-layout|Feature: Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow]]
- **Feature Specification (Hardening & piKMS)**: [[features/yocto-hardening-clean-console-pikms|Feature: HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment]]
- **Feature Specification (Blacksail & RTC)**: [[features/yocto-blacksail-rtc-and-distclean|Feature: Yocto 6.1 (Blacksail), HW-084 (DS3231) RTC & Workspace Distclean]]
- **Technical Specification (tty.hsm Naming & `gphsm devices` Output)**: [[Specification/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output|Specification: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]
- **Technical Specification (tty.hsm Permissions & Raw-Device TTY Compat)**: [[Specification/Fix tty.hsm Permissions and Raw-Device TTY Compatibility|Specification: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]
- **Technical Specification (Bundle Target & Verification)**: [[Specification/Fix BitBake do_update-bundle Task Failure During make yocto-bundle|Specification: Fix BitBake do_update-bundle Task Failure During make yocto-bundle]]
- **Technical Specification (Persistent Auth State)**: [[Specification/Persistent Authentication and User Account State Across Reboots|Specification: Persistent Authentication & User Account State Across Reboots]]
- **Technical Specification (Network Strip & Clean Layout)**: [[Specification/Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow|Specification: Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow]]
- **Technical Specification (Hardening & piKMS)**: [[Specification/HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment|Specification: HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment]]
- **Technical Specification (Blacksail & RTC)**: [[Specification/Yocto 6.1 Blacksail Upgrade, HW-084 DS3231 RTC Integration and Workspace Distclean|Specification: Yocto 6.1 Blacksail Upgrade, HW-084 RTC & Distclean]]
- **Implementation Plan (tty.hsm Naming & `gphsm devices` Output)**: [[Plan/Linux tty.hsm Naming, Duplicate gphsm devices Fix, and Prod-Debug Output Implementation Plan|Implementation Plan: Linux /dev/tty.hsm* Naming, Duplicate gphsm devices Fix, and Prod/Debug Output]]
- **Implementation Plan (tty.hsm Permissions & Raw-Device TTY Compat)**: [[Plan/Fix tty.hsm Permissions and Raw-Device TTY Compatibility Implementation Plan|Implementation Plan: Fix /dev/tty.hsm* Permissions & Raw-Device / TTY Compatibility]]
- **Implementation Plan (Bundle Target & Verification)**: [[Plan/Fix BitBake do_update-bundle Task Failure During make yocto-bundle Implementation Plan|Implementation Plan: Fix BitBake do_update-bundle Task Failure During make yocto-bundle]]
- **Implementation Plan (Persistent Auth State)**: [[Plan/Persistent Authentication and User Account State Across Reboots Implementation Plan|Implementation Plan: Persistent Authentication & User Account State Across Reboots]]
- **Implementation Plan (Network Strip & Clean Layout)**: [[Plan/Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow Implementation Plan|Implementation Plan: Kernel Network Stripping, Clean Subrepo Architecture, Environment Conditioning, and gphsm Workflow]]
- **Implementation Plan (Hardening & piKMS)**: [[Plan/HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment Implementation Plan|Implementation Plan: HSM Yocto OS Hardening, Clean Console, U-Boot Network Deactivation, and gphsm CLI Alignment]]
- **Implementation Plan (Blacksail & RTC)**: [[Plan/Yocto 6.1 Blacksail Upgrade, HW-084 DS3231 RTC Integration and Workspace Distclean Implementation Plan|Implementation Plan: Yocto 6.1 Blacksail Upgrade, HW-084 RTC & Distclean]]
- **Operational Guide**: [[Development/Yocto Build and RAUC Update Guide|Yocto Build and RAUC Update Guide]]
- **Source Code**: [`hsm-yocto-offgrid-rpi/`](file:///Users/gpfister/Development/Projects/gpfister/nrf52840-hsm/hsm-yocto-offgrid-rpi)
