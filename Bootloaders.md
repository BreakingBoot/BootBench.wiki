# Bootloaders

Every project in the corpus, grouped by type. Each page explains what the bootloader does at boot, the stages it runs through and how each stage passes state to the next, why it is classified as it is, the attack surfaces its CVEs touch, and what it defends itself with.

## Firmware bootloader (`type1`)

| Bootloader | What it is |
|---|---|
| [LakeBIOS](Bootloaders-LakeBIOS) | Minimal experimental x86 BIOS implementation. |
| [coreboot](Bootloaders-coreboot) | Open-source replacement for proprietary x86 firmware. |
| [edk2](Bootloaders-edk2) | TianoCore's reference implementation of UEFI. |
| [edk2-platforms](Bootloaders-edk2-platforms) | Board support built on EDK-II. |
| [firmware-open](Bootloaders-firmware-open) | System76's open firmware distribution. |
| [hostboot](Bootloaders-hostboot) | IBM OpenPOWER host firmware. |
| [lbmk](Bootloaders-lbmk) | Libreboot's build system, packaging coreboot with free payloads. |
| [mu_basecore](Bootloaders-mu_basecore) | Microsoft's Project Mu fork of EDK-II. |
| [openbios](Bootloaders-openbios) | Free IEEE 1275 Open Firmware implementation. |
| [openfirmware](Bootloaders-openfirmware) | Mitch Bradley's original IEEE 1275 Open Firmware. |
| [opensbi](Bootloaders-opensbi) | RISC-V Supervisor Binary Interface reference implementation. |
| [oreboot](Bootloaders-oreboot) | coreboot rewritten in Rust, with no C. |
| [seabios](Bootloaders-seabios) | Open-source legacy BIOS implementation, commonly a coreboot payload. |
| [slimbootloader](Bootloaders-slimbootloader) | Intel's lightweight, fast-boot firmware for IoT and embedded x86. |

## OS bootloader (`type2`)

| Bootloader | What it is |
|---|---|
| [CloverBootloader](Bootloaders-CloverBootloader) | Clover, an earlier macOS-focused UEFI bootloader. |
| [MiniVisorPkg](Bootloaders-MiniVisorPkg) | Minimal research hypervisor loadable from UEFI. |
| [OpenCorePkg](Bootloaders-OpenCorePkg) | OpenCore, a UEFI bootloader for running macOS on unsupported hardware. |
| [aboot](Bootloaders-aboot) | Android bootloader (the historical Alpha aboot in this corpus). |
| [bootboot](Bootloaders-bootboot) | Multi-architecture boot protocol and reference loaders. |
| [bootloader](Bootloaders-bootloader) | rust-osdev/bootloader, a Rust x86_64 kernel loader. |
| [chameleon](Bootloaders-chameleon) | Legacy Darwin/x86 boot loader. |
| [depthcharge](Bootloaders-depthcharge) | ChromeOS bootloader, a coreboot payload. |
| [easyboot](Bootloaders-easyboot) | Multi-kernel boot manager built on the BOOTBOOT protocol. |
| [grub](Bootloaders-grub) | GNU GRUB 2, the dominant Linux boot loader. |
| [ipxe](Bootloaders-ipxe) | Open-source network boot firmware. |
| [kexec-tools](Bootloaders-kexec-tools) | Userspace tooling to boot a new kernel from a running one. |
| [limine](Bootloaders-limine) | Modern multi-protocol bootloader for x86 and aarch64. |
| [linuxboot](Bootloaders-linuxboot) | Replaces UEFI DXE with a Linux kernel and userspace. |
| [lk](Bootloaders-lk) | Little Kernel, a small embedded OS used as a bootloader. |
| [lk2nd](Bootloaders-lk2nd) | Second-stage LK bootloader for msm8916 mainline Linux. |
| [open-iscsi](Bootloaders-open-iscsi) | Linux iSCSI initiator, used for network root and boot. |
| [petitboot](Bootloaders-petitboot) | kexec-based bootloader for OpenPOWER. |
| [quibble](Bootloaders-quibble) | Open-source Windows boot loader replacement. |
| [refind](Bootloaders-refind) | Graphical UEFI boot manager. |
| [shim](Bootloaders-shim) | Signed first-stage UEFI loader that extends Secure Boot to distro keys. |
| [skiboot](Bootloaders-skiboot) | OPAL firmware for OpenPOWER. |
| [syslinux](Bootloaders-syslinux) | SYSLINUX family: SYSLINUX, ISOLINUX, PXELINUX, EXTLINUX. |
| [systemd](Bootloaders-systemd) | systemd, whose systemd-boot is a minimal UEFI boot manager. |
| [tboot-mirror](Bootloaders-tboot-mirror) | Trusted Boot, a pre-kernel module for Intel TXT measured launch. |
| [tosaithe](Bootloaders-tosaithe) | Minimal UEFI boot menu and Stivale2 loader. |
| [u-root](Bootloaders-u-root) | Go userspace and bootloader for LinuxBoot. |
| [x86-bootloader](Bootloaders-x86-bootloader) | Teaching-scale x86 bootloader. |

## Monolithic bootloader (`type3`)

| Bootloader | What it is |
|---|---|
| [Adafruit_nRF52_Bootloader](Bootloaders-Adafruit_nRF52_Bootloader) | UF2 and DFU bootloader for nRF52 boards. |
| [IMBootloader](Bootloaders-IMBootloader) | IMProject bootloader for STM32. |
| [STM32duino-bootloader](Bootloaders-STM32duino-bootloader) | USB DFU bootloader for STM32F1 boards. |
| [arduino-variometer](Bootloaders-arduino-variometer) | Arduino variometer project including its bootloader. |
| [arm-trusted-firmware](Bootloaders-arm-trusted-firmware) | Trusted Firmware-A, the Arm secure-world reference. |
| [barebox](Bootloaders-barebox) | U-Boot alternative with a Linux-like driver model. |
| [firmware](Bootloaders-firmware) | Meshtastic device firmware. |
| [harmony](Bootloaders-harmony) | Microchip Harmony bootloader framework. |
| [katapult](Bootloaders-katapult) | CAN, USB and UART bootloader for MCUs, common on 3D printer boards. |
| [mbed-bootloader](Bootloaders-mbed-bootloader) | Mbed OS bootloader with firmware update support. |
| [mcuboot](Bootloaders-mcuboot) | Secure bootloader for 32-bit microcontrollers. |
| [openblt](Bootloaders-openblt) | Open-source bootloader for automotive and embedded MCUs. |
| [optiboot](Bootloaders-optiboot) | The small AVR bootloader shipped on most Arduino boards. |
| [redboot](Bootloaders-redboot) | RedBoot, the eCos-based ROM monitor. |
| [rustBoot](Bootloaders-rustBoot) | Secure bootloader for MCUs written in Rust. |
| [stm32-mw-openbl](Bootloaders-stm32-mw-openbl) | STMicroelectronics OpenBootLoader middleware. |
| [tock-bootloader](Bootloaders-tock-bootloader) | Bootloader for the Tock embedded OS. |
| [trusted-firmware-m](Bootloaders-trusted-firmware-m) | Trusted Firmware-M, the Armv8-M secure runtime. |
| [u-boot](Bootloaders-u-boot) | Das U-Boot, the dominant embedded bootloader. |
| [wolfBoot](Bootloaders-wolfBoot) | Portable secure bootloader from wolfSSL. |
