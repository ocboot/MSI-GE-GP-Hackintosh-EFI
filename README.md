# MSI GE GP — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-7-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **MSI GE GP** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **MSI GE62 2QD MS-16J2** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GE-GP-Hackintosh-EFI/releases/download/latest/MSI-GE62-2QD-MS-16J2-EFI.7z) · [Details](https://ocboot.com/msi-ge62-2qd-ms-16j2-efi/) |
| **MSI GE62 GP62 6QC 6QD 6QE VR 6RV 6QF 6RF** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GE-GP-Hackintosh-EFI/releases/download/latest/MSI-GE62-GP62-6QC-6QD-6QE-VR-6RV-6QF-6RF-EFI.7z) · [Details](https://ocboot.com/msi-ge62-gp62-6qc-6qd-6qe-vr-6rv-6qf-6rf-efi/) |
| **MSI GE63VR 7RF MS-16P1** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GE-GP-Hackintosh-EFI/releases/download/latest/MSI-GE63VR-7RF-MS-16P1-EFI.7z) · [Details](https://ocboot.com/msi-ge63vr-7rf-ms-16p1-efi/) |
| **MSI GE70 2PE 2OC 2OD 2OE MS-1757** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GE-GP-Hackintosh-EFI/releases/download/latest/MSI-GE70-2PE-2OC-2OD-2OE-MS-1757-EFI.7z) · [Details](https://ocboot.com/msi-ge70-2pe-2oc-2od-2oe-ms-1757-efi/) |
| **MSI GE75 Raider 10SGS MS-17E9** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GE-GP-Hackintosh-EFI/releases/download/latest/MSI-GE75-Raider-10SGS-MS-17E9-EFI.7z) · [Details](https://ocboot.com/msi-ge75-raider-10sgs-ms-17e9-efi/) |
| **MSI GE76 GP76 MS-17K2** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GE-GP-Hackintosh-EFI/releases/download/latest/MSI-GE76-GP76-MS-17K2-EFI.7z) · [Details](https://ocboot.com/msi-ge76-gp76-ms-17k2-efi/) |
| **MSI GP65 Leopard 9SD MS-16U1** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GE-GP-Hackintosh-EFI/releases/download/latest/MSI-GP65-Leopard-9SD-MS-16U1-EFI.7z) · [Details](https://ocboot.com/msi-gp65-leopard-9sd-ms-16u1-efi/) |

## Model Notes & BIOS Settings

### MSI GE62 2QD MS-16J2

Verified on Catalina 10.15.7; may also support Big Sur. BIOS settings: enable EHCI Hand-off, disable Fast Boot, set Boot Mode to UEFI, and disable Secure Boot; legacy notes record the CFG Lock offset as `setup_var 0x37`.

### MSI GE62 GP62 6QC 6QD 6QE VR 6RV 6QF 6RF

Requires updating to the latest BIOS. Occasionally it may fail to boot into macOS; if this happens, unplug the AC adapter, shut down completely, then power on and boot directly into macOS. Wi-Fi connects properly; Bluetooth does not work well.

BIOS settings: In the BIOS Advanced tab, press Right Ctrl + Right Shift + Left Alt + F2 to unlock the hidden advanced menu. Locate XHCI Hand-off under USB Configuration and set it to Enabled; find the DVMT option and change 64MB to 128MB; then disable Secure Boot in Security and disable Fast Boot in Boot. However, some users report that leaving the other settings untouched and only disabling Secure Boot still allows installation—please test on your own machine.

External displays only support 30Hz; if you get a black screen, set the external monitor refresh rate to 30Hz in Display settings to get video output. Audio notes: first, do not mute/turn off volume in Windows; second, audio may disappear after rebooting from Windows—shut down completely and cold-boot directly into macOS to restore it (cause currently unknown). Webcam does not work; MiniDP output is untested (should work); the USB-C port is cut-down/throttled with very mediocre speeds, while other USB ports run at normal speeds.

Before using this EFI, be sure to update the BIOS first by downloading the BIOS for this model from MSI's official website and following the included instructions.

In the unlocked BIOS menu, look for CFG Lock and DVMT; it is recommended to disable CFG Lock and set DVMT to 64MB or higher.

6th Gen CPUs support up to Monterey 12. If you need to install macOS 13 (Ventura), rename `config-13.plist` to `config.plist`.

Theoretically compatible across i7-6700HQ variants such as GE62VR 6RF and other 6th Gen GE62 models (e.g., 6QD, 6QF).

### MSI GE63VR 7RF MS-16P1

Bluetooth is unsupported; everything else generally works well.

### MSI GE70 2PE 2OC 2OD 2OE MS-1757

Please update the BIOS to version 620 first (available on MSI's official website; older versions might work, but updating is recommended). If you get an 8-Apple graphical glitch upon booting into macOS, close and reopen the lid, then change the display resolution to 1600x900. Reading the notes inside the EFI package carefully will help ensure a successful install.

Important Notes:

Disable Secure Boot in BIOS.

1. Update BIOS to version 620 first (refer to MSI's official guide; older versions may work, though updating is recommended).

2. Disable CFG Lock and configure DVMT: press Space at the OpenCore picker, select `modGRUBShell`, and enter the following commands in the shell:

`setup_var 0x62 0x0`
(Disables CFG Lock)

`setup_var 0x2C1 0x2`
(Sets DVMT Pre-Allocated to 64MB)

`setup_var 0x2C2 0x3`
(Sets DVMT Total to MAX)

All three changes are mandatory, otherwise macOS will fail to boot.

3. If you encounter an 8-Apple screen glitch on boot, close and reopen the lid, then set the display resolution to 1600x900.

### MSI GE75 Raider 10SGS MS-17E9

A relatively uncommon MSI laptop for Hackintosh. This 10th Gen machine pairs with an RTX 2080 Super dGPU, and the configuration is fairly straightforward and easy to install. The dGPU is unsupported in macOS and runs off the iGPU.

### MSI GE76 GP76 MS-17K2

The same EFI covers both GE76 and GP76 models. Ethernet is unsupported.

Ethernet cannot be driven, and audio will stop working if you reboot into macOS from Windows—shut down completely and cold-boot directly into macOS to restore sound.

### MSI GP65 Leopard 9SD MS-16U1

9th Gen 144Hz gaming laptop.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/MSI-GE-GP-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
