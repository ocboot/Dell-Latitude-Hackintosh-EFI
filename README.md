# Dell Latitude — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-11-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Dell Latitude** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Dell Latitude 3390 2-in-1** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases/download/latest/Dell-Latitude-3390-2-in-1-EFI.7z) · [Details](https://ocboot.com/dell-latitude-3390-2-in-1-efi/) |
| **Dell Latitude 3410 3510** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases/download/latest/Dell-Latitude-3410-3510-EFI.7z) · [Details](https://ocboot.com/dell-latitude-3410-3510-efi/) |
| **Dell Latitude 5285 5290 2-in-1** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases/download/latest/Dell-Latitude-5285-5290-2-in-1-EFI.7z) · [Details](https://ocboot.com/dell-latitude-5285-5290-2-in-1-efi/) |
| **Dell Latitude 7200 2-in-1** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases/download/latest/Dell-Latitude-7200-2-in-1-EFI.7z) · [Details](https://ocboot.com/dell-latitude-7200-2-in-1-efi/) |
| **Dell Latitude 7214 7414 5414** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases/download/latest/Dell-Latitude-7214-7414-5414-EFI.7z) · [Details](https://ocboot.com/dell-latitude-7214-7414-5414-efi/) |
| **Dell Latitude 7280 7380 7480** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases/download/latest/Dell-Latitude-7280-7380-7480-EFI.7z) · [Details](https://ocboot.com/dell-latitude-7280-7380-7480-efi/) |
| **Dell Latitude 7290 7390 7490 5289 7389** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases/download/latest/Dell-Latitude-7290-7390-7490-5289-7389-EFI.7z) · [Details](https://ocboot.com/dell-latitude-7290-7390-7490-5289-7389-efi/) |
| **Dell Latitude 7300 7400 5300** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases/download/latest/Dell-Latitude-7300-7400-5300-EFI.7z) · [Details](https://ocboot.com/dell-latitude-7300-7400-5300-efi/) |
| **Dell Latitude 7370** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases/download/latest/Dell-Latitude-7370-EFI.7z) · [Details](https://ocboot.com/dell-latitude-7370-efi/) |
| **Dell Latitude 7470 E7270 E7470** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases/download/latest/Dell-Latitude-7470-E7270-E7470-EFI.7z) · [Details](https://ocboot.com/dell-latitude-7470-e7270-e7470-efi/) |
| **Dell Latitude 9410 - 9410 2-in-1** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases/download/latest/Dell-Latitude-9410-9410-2-in-1-EFI.7z) · [Details](https://ocboot.com/dell-latitude-9410-2-in-1-efi/) |

## Model Notes & BIOS Settings

### Dell Latitude 3390 2-in-1

Wireless card replaced with DW1560; on Sonoma and newer, OCLP patches are required.

If using an Intel wireless card, use the Intel Wi-Fi config included in the EFI.

### Dell Latitude 3410 3510

Change SATA mode to AHCI in BIOS.

Set Secure Boot to Off.

Working: iGPU, audio, Ethernet, Wi-Fi, Bluetooth, HiDPI, trackpad, USB Type-C, battery. External display status unknown.

### Dell Latitude 5285 5290 2-in-1

iGPU only (no dGPU), Wi-Fi only (no Ethernet port). Trackpad is not supported, while the touchscreen works — this laptop is a bit like a Surface.

Latitude 5285 and 5290 2-in-1 are basically identical; the 5290 switches to a 7.5th Gen i5-8350U, but iGPU configuration and all other hardware are the same, so the EFI is compatible across both.

No Ethernet port.

Battery percentage, multi-touch trackpad, touchscreen, Bluetooth, and Wi-Fi work.

### Dell Latitude 7200 2-in-1

Touchscreen works; trackpad does not.

With the ALC295 audio codec, rebooting from Windows into macOS results in no audio; shut down and power on directly into macOS to get sound.

Wi-Fi and Bluetooth work.

Special note: in BIOS, change Thermal Management to High Performance mode; otherwise the CPU will run at 300MHz in macOS and become extremely laggy.

### Dell Latitude 7214 7414 5414

Dell Latitude 7214 Rugged Extreme laptop (6th Gen CPU). Maximum supported macOS is Monterey 12.

Three BIOS settings:

1. Change boot entry, Boot Mode to UEFI
2. Set Secure Boot to Disabled
3. Set SATA mode to AHCI

Trackpad works, though the Trackpad preference pane does not show up.

### Dell Latitude 7280 7380 7480

Dell Latitude 7280/7380/7480 — all 6th Gen models share compatibility; wireless card is typically Intel.

For 6th Gen hardware, Monterey 12 is recommended.

### Dell Latitude 7290 7390 7490 5289 7389

Tailored for Latitude 7290/7390/7490 laptops with 7.5th Gen CPUs, no dGPU, 1080P display. Overall, installation is straightforward.

Bluetooth on Qualcomm wireless cards can be recognized.

Most models ship with an Intel wireless card, which can be driven.

Overall a fairly complete laptop; for AirDrop and Handoff, replacing the wireless card with a native/OOB Broadcom wireless card is recommended.

Non-2-in-1.

### Dell Latitude 7300 7400 5300

EFI tailored for Dell Latitude 7300/7400/5300 laptops with 7.5th Gen CPUs.

### Dell Latitude 7370

Requires enabling DVMT 64MB.

3K display automatically enables HiDPI.

Wireless card works.

Touch input works properly; battery works properly.

1. Enable DVMT 64MB:

modGRUBShell

setup_var 0x432 0x3

The tool above is visible by pressing Space on the OpenCore picker.

### Dell Latitude 9410 - 9410 2-in-1

The EFI should be compatible across both 9410 and 9410 2-in-1.

Touchscreen does not work, and the trackpad doesn't work well either — use a mouse instead.

Wireless card replaced with a dw1820a; on Sonoma, Wi-Fi works while Bluetooth does not.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Dell-Latitude-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
