# EFI for Lenovo IdeaPad S145-15IIL (Intel® Core™ i3-1005G1)

![macOS Sequoia](https://olhardigital.com.br/wp-content/uploads/2024/06/macos_sequoia-1024x576.png)

> **Turn your Lenovo IdeaPad S145 into a perfect Hackintosh!**

---

## About This Project

This repository provides a complete OpenCore EFI folder for the **Lenovo IdeaPad S145-15IIL (81W8)** with **Intel® Core™ i3-1005G1** (Ice Lake, 10th Gen). It contains the ACPI patches, kexts, drivers and `config.plist` needed for a stable Hackintosh.

The recommended EFI is in **`EFI_REBUILT/EFI`**. Hardware information below was read from the actual machine with `lscpu`, `dmidecode` and `lspci` on **2026-12-03**.

| Item | Value |
|---|---|
| OpenCore | **1.0.6** (`EFI_REBUILT/EFI`) |
| SMBIOS | **MacBookPro16,2** |
| macOS | Big Sur 11.x / Sonoma 14.x (tested assets); SMBIOS also supports Sequoia 15.x |
| Config | `EFI/OC/config.plist` |
| Boot args | `-v keepsyms=1 debug=0x100 msgbuf=1048576 igfxonln=1 -noDC9 darkwake=0 TSC_sync_margin=0 -vi2c-force-polling -btlfxallowanyaddr` |
| SecureBootModel | `Disabled` |
| Picker | OpenCanopy (`External`), timeout 3, `HideAuxiliary` |

---

## Laptop Factory Specs

| Component | Model |
|---|---|
| Platform | Lenovo IdeaPad S145-15IIL (81W8) |
| Processor | Intel® Core™ i3-1005G1 (2 cores / 4 threads, Ice Lake, 1.20 GHz) |
| Graphics | Intel® Iris® Plus Graphics G1 (Ice Lake, PCI `8086:8a56`) |
| Audio | Realtek ALC230 / Ice Lake-LP Smart Sound Technology (`8086:34c8`) |
| Storage | 256 GB NVMe SSD (SCY SM2269XT, PCI `1f03:2269`) |
| Memory | 4 GB DDR4-2667 soldered (Samsung `M471A5244CB0-CTD`) |
| BIOS | LENOVO `DKCN55WW` (2022-05-24) |
| Wi-Fi | Realtek RTL8822CE 802.11ac PCIe (`10ec:c82f`) |

---

## Laptop Upgrades

| Component | Notes |
|---|---|
| Memory | 1× SODIMM slot free; max 20 GB total (4 GB soldered + 16 GB SODIMM) |
| Storage | M.2 2280 NVMe; the installed drive is 256 GB |
| Wi-Fi | RTL8822CE is driven by `RTL88WiFi.kext` + `IO80211FamilyLegacy.kext` + `IOSkywalkFamily.kext`; some Continuity features may not work |

---

## EFI Overview

| Option | Information |
|---|---|
| SMBIOS | MacBookPro16,2 |
| OpenCore | 1.0.6 |
| macOS install images | Downloaded from Apple via `gibMacOS` / `macrecovery` |
| Config file | `EFI/OC/config.plist` |
| Recommended EFI | `EFI_REBUILT/EFI` |

> The SMBIOS serial, MLB, UUID and ROM inside `config.plist` are **placeholders from the build machine**. Generate your own with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) before using iServices.

---

## BIOS Settings

Restart the laptop and press **F2** repeatedly to enter BIOS/UEFI setup.

### Security
* **Secure Boot**: `Disabled`
* **Intel SGX**: `Disabled`
* **Intel VT-d**: `Enabled` — the EFI uses `DisableIoMapper` / `DisableIoMapperMapping`

### Boot
* **Fast Boot**: `Disabled`
* **CSM Support**: `Disabled`
* **Boot Mode**: `UEFI Only`

### Configuration / Advanced
* **Intel Virtualization Technology (VT-x)**: `Enabled`
* **DVMT Pre-Allocated Memory**: `64 MB` or `128 MB` (choose the highest available)
* **XHCI Hand-off**: `Enabled`
* **SATA Mode**: `AHCI` (never `RAID` / Intel RST)

*BIOS option names vary by firmware version. Save changes before exiting.*

---

## Benchmarks

Geekbench 6 results for this Hackintosh:

- **CPU**: <https://browser.geekbench.com/v6/cpu/13545229>
- **iGPU Metal**: <https://browser.geekbench.com/v6/compute/4698032>
- **iGPU OpenCL**: <https://browser.geekbench.com/v6/compute/4698039>

---

## ACPI Patches (`EFI/OC/ACPI`)

| File | Description |
|---|---|
| `SSDT-ALS0.aml` | Ambient Light Sensor support |
| `SSDT-EC.aml` | Embedded Controller device for battery/sensors |
| `SSDT-HPET.aml` | HPET patch |
| `SSDT-PLUG.aml` | CPU power management (`PluginType`) |
| `SSDT-PNLF.aml` | Backlight control (Panel device) |
| `SSDT-RTCAWAC.aml` | RTC / AWAC patch |
| `SSDT-SBUS-MCHC.aml` | SMBus and Memory Controller support |
| `SSDT-USBX.aml` | USB power properties |

---

## Kexts Used (`EFI/OC/Kexts`)

| Kext | Version | Description |
|---|---|---|
| `ACPIBatteryManager` | 1.90.1 | Battery status and management |
| `AMFIPass` | 1.4.1 | AMFI bypass for patched systems |
| `AppleALC` | 1.9.6 | Onboard audio (ALC230, `layout-id 13`) |
| `BlueToolFixup` | 2.7.2 | Bluetooth fixes for non-Apple cards |
| `BrightnessKeys` | 1.0.4 | Brightness hotkeys |
| `CpuTscSync` | 1.1.3 | CPU TSC synchronization |
| `ECEnabler` | 1.0.6 | EC reads wider than 8 bits |
| `IO80211FamilyLegacy` | 12.0 | Legacy Wi-Fi stack |
| `IOSkywalkFamily` | 1.0 | Network stack support |
| `Lilu` | 1.7.2 | Core patching framework |
| `NVMeFix` | 1.1.4 | NVMe power management / compatibility |
| `RestrictEvents` | 1.1.7 | Blocks unwanted macOS events |
| `RTL88WiFi` | 1.0.0 | Realtek RTL8822CE Wi-Fi |
| `SMCLightSensor` | 1.3.8 | Ambient light sensor |
| `SMCProcessor` | 1.3.8 | CPU sensors |
| `SMCSuperIO` | 1.3.8 | Fan and sensor support |
| `USBMap` | 1.0 | USB port mapping |
| `VirtualSMC` | 1.3.8 | SMC emulation (required) |
| `VoodooI2C` | 2.9.1 | I2C touchpad support |
| `VoodooI2CHID` | 1.0 | I2C HID devices |
| `VoodooPS2Controller` | 2.3.8 | PS/2 keyboard / touchpad |
| `WhateverGreen` | 1.7.1 | iGPU / graphics patches |

---

## Drivers (`EFI/OC/Drivers`)

| Driver | Description |
|---|---|
| `OpenCanopy.efi` | Graphical OpenCore picker |
| `OpenHfsPlus.efi` | HFS+ filesystem driver |
| `OpenLinuxBoot.efi` | Linux boot entry generation |
| `OpenRuntime.efi` | OpenCore runtime services |
| `ResetNvramEntry.efi` | NVRAM reset entry |

---

## Config Highlights

* **SMBIOS**: `MacBookPro16,2`
* **boot-args**: verbose + debug logging (`-v keepsyms=1 debug=0x100 msgbuf=1048576`), plus iGPU/I2C/Bluetooth fixes.
* **Security**: `SecureBootModel = Disabled`, `Vault = Optional`, `DmgLoading = Signed`, `ScanPolicy = 0`.
* **Picker**: `PickerMode = External` (OpenCanopy), `Timeout = 3`, `HideAuxiliary = True`, `LauncherOption = Full`.
* **Kernel quirks**: `AppleXcpmCfgLock`, `CustomSMBIOSGuid`, `DisableIoMapper`, `DisableIoMapperMapping`, `DisableLinkeditJettison`, `DisableRtcChecksum`, `PanicNoKextDump`, `PowerTimeoutKernelPanic`.
* **Booter quirks**: `AvoidRuntimeDefrag`, `DevirtualiseMmio`, `EnableSafeModeSlide`, `ProtectUefiServices`, `ProvideCustomSlide`, `RebuildAppleMemoryMap`, `SyncRuntimePermissions`.
* **iGPU**: `AAPL,ig-platform-id = 0x8A520000`, `device-id = 0x8A52` via `DeviceProperties`.
* **Audio**: `layout-id = 13` on `PciRoot(0x0)/Pci(0x1F,0x3)`.

---

## Repository Layout

```
EFI_REBUILT/
├── EFI/                  # OpenCore EFI (BOOT + OC) — use this one
│   ├── BOOT/BOOTx64.efi
│   └── OC/
│       ├── ACPI/
│       ├── Drivers/
│       ├── Kexts/
│       ├── Resources/
│       ├── config.plist
│       └── OpenCore.efi
├── Linux/                # systemd-boot entries for the host (not needed for macOS)
└── tools/                # maintainer backup / deploy scripts (not needed for macOS)
```

`EFI/` at the repository root is the original source tree; `EFI_REBUILT/EFI` is the cleaned, recommended build.

---

## Checksums

| File | SHA-256 |
|---|---|
| `EFI_REBUILT/EFI/OC/OpenCore.efi` | `0a51419dda3f4555e4c472adc480a91310622194e1fdef3db536acf1ccb75ffe` |
| `EFI_REBUILT/EFI/OC/config.plist` | `86d67170a53b9ca551f8173383319153785b4673e7fd2750800e2f9c26a0ca44` |

---

## Important Note

> **Generate your own SMBIOS data.** The serial/MLB/UUID/ROM in `config.plist` belong to the build machine. Replace them with GenSMBIOS output before signing in to iCloud, iMessage or FaceTime.

* `USBMap.kext` is mapped for this exact laptop. If your USB ports differ, remap them.
* Wi-Fi via `RTL88WiFi` may not support every Continuity feature.
* Always keep a working OpenCore backup and a Linux/Windows rescue entry before changing `config.plist`.

---

## Post-Installation & Optimizations

* **Generate SMBIOS serials** with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and edit `config.plist` with [ProperTree](https://github.com/corpnewt/ProperTree).
* **Update OpenCore and kexts** regularly; keep `Lilu` and `VirtualSMC` in sync.
* **Graphics**: verify Metal/OpenCL acceleration with the benchmarks above; adjust `WhateverGreen` / iGPU properties if needed.
* **USB mapping**: remap with `USBMap` if a port does not work.
* **Power management**: monitor CPU temperature and package power with HWMonitor (VirtualSMC).

---

## Acknowledgements 🙏

Special thanks to the developers and contributors of:

- [**OpenCore**](https://github.com/acidanthera/OpenCorePkg)
- [**OCAuxiliaryTools**](https://github.com/ic005k/OCAuxiliaryTools)
- [**ProperTree**](https://github.com/corpnewt/ProperTree)
- [**GenSMBIOS**](https://github.com/corpnewt/GenSMBIOS)
- [**gibMacOS**](https://github.com/corpnewt/gibMacOS)
- [**Hackintool**](https://github.com/benbaker76/Hackintool)
- [**IORegistryExplorer**](https://github.com/utopia-team/IORegistryExplorer)
- [**MaciASL**](https://github.com/acidanthera/MaciASL)

Special thanks to **@MaLd0n** for his professional Hackintosh consulting since 2006.

---

## Contact & Feedback 📬

Stay connected and follow the Hackintosh journey:

| Platform | Link |
|---|---|
| Facebook | [alebypegasus](https://facebook.com/alebypegasus) |
| Instagram | [alebypegasus](https://instagram.com/alebypegasus) |
| X | [alebypegasus](https://x.com/alebypegasus) |
| LinkedIn | [alebypegasus](https://linkedin.com/in/alebypegasus) |
| TikTok | [alebypegasus](https://tiktok.com/@alebypegasus) |
| Reddit | [alebypegasus](https://reddit.com/u/alebypegasus) |
| Telegram | [alebypegasus](https://telegram.me/alebypegasus) |

---

🌟 Let’s connect and grow together! Feel free to reach out on any of these platforms. 😊

**Thank you for visiting!** 😊
