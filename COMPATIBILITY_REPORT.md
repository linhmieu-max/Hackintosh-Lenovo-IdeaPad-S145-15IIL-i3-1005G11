# COMPATIBILITY_REPORT — macOS Sonoma 14.8.9 trên Lenovo IdeaPad S145-15IIL

> Mục tiêu: macOS **14.8.9 (build 23J631)** đang có trên `/dev/sda2`.
> Báo cáo phân biệt rõ 3 mức:
> **A. kiểm tra tĩnh** (config/kext/ACPI),
> **B. xác minh từ phần cứng** (Linux đọc được),
> **C. đã boot-test thật** (chưa có — chưa triển khai).

## 1. SMBIOS

| Mục | Giá trị |
|---|---|
| Model | `MacBookPro16,2` |
| `Automatic` | `true` |
| `UpdateSMBIOSMode` | `Custom` |
| `CustomSMBIOSGuid` | `true` |
| `SpoofVendor` | `true` |
| Serial / MLB / SystemUUID | **đã ẩn trong báo cáo** (giữ nguyên giá trị người dùng đang có trong config) |

**Lý do chọn `MacBookPro16,2`:**

- Đây là MacBook Pro 13" 2020 dùng CPU **Ice Lake**, được Sonoma 14 hỗ trợ
  chính thức; `board-id` phù hợp để `X86PlatformPlugin` load với CPU Ice Lake.
- Giữ nguyên model/serial/MLB hiện có của bản cài → không phải tạo serial
  mới, không làm mất danh tính iCloud/iMessage đã dùng.
- `MacBookAir9,1` (i3-1000NG4, 2C/4T) gần với i3-1005G1 hơn về số nhân,
  nhưng đổi sang model đó sẽ cần serial/MLB mới và đăng nhập lại iCloud.
  Không có lý do kỹ thuật bắt buộc phải đổi.
- `ROM` trong config = `00:45:e2:5f:6b:61`, **khớp đúng MAC của wlan0**
  (RTL8822CE) trên máy → phù hợp cho iServices.

## 2. Kext (27 entry, đúng thứ tự load)

| # | Kext | Phiên bản | Vai trò | Trạng thái |
|---|---|---|---|---|
| 1 | Lilu | 1.7.2 | patch engine | A |
| 2 | AMFIPass | 1.4.1 | cho phép legacy Wi-Fi stack (MinKernel 23.0.0) | A |
| 3 | IOSkywalkFamily (patched) | 1.0 | Wi-Fi stack | A |
| 4 | IO80211FamilyLegacy (patched) | 12.0 | Wi-Fi stack | A |
| 5 | RTL88WiFi | 1.0.0 | driver RTL8822CE `10ec:c82f` | A |
| 6 | VirtualSMC | 1.3.8 | SMC giả lập | A |
| 7 | SMCProcessor | 1.3.8 | sensor CPU | A |
| 8 | SMCSuperIO | 1.3.8 | sensor EC/fan | A |
| 9 | SMCLightSensor | 1.3.8 | ambient light (ALS0) | A |
| 10 | WhateverGreen | 1.7.1 | iGPU/backlight/HDMI | A |
| 11 | AppleALC | 1.9.6 | audio | A |
| 12 | BrightnessKeys | 1.0.4 | phím sáng màn hình | A |
| 13 | NVMeFix | 1.1.4 | NVMe power management | A |
| 14 | RestrictEvents | 1.1.7 | giảm log/CPU name | A |
| 15 | ECEnabler | 1.0.6 | đọc EC field > 8 bit | A |
| 16 | ACPIBatteryManager | 1.90.1 | pin | A |
| 17 | CpuTscSync | 1.1.3 | đồng bộ TSC | A |
| 18 | VoodooPS2Controller | 2.3.8 | bàn phím PS/2 | A |
| 19 | VoodooInput (PS2 plugin) | 1.1.7 | multitouch chung | A |
| 20 | VoodooPS2Keyboard | 2.3.8 | bàn phím | A |
| 21 | VoodooPS2Mouse | 2.3.8 | chuột PS/2 | A |
| 22 | VoodooPS2Trackpad | 2.3.8 | trackpad PS/2 (nếu có) | A |
| 23 | VoodooGPIO | 1.1 | GPIO cho I2C | A |
| 24 | VoodooI2CServices | 1.0 | service I2C | A |
| 25 | VoodooI2C | 2.9.1 | I2C HID | A |
| 26 | VoodooI2CHID | 1.0 | touchpad ELAN0633/SYNA2B61 | A |
| 27 | USBMap | 1.0 | map cổng USB (đã dựng lại) | A |

Kiểm tra dependency: **không thiếu**, **không có bundle id trùng**, thứ tự
load thỏa `OSBundleLibraries` (VoodooGPIO/VoodooI2CServices trước VoodooI2C;
VoodooPS2Controller trước các plugin; Lilu trước AMFIPass).

### 2.1. Kext đã bỏ so với EFI cũ

| Kext | Lý do bỏ |
|---|---|
| `CPUFriend` + `CPUFriendDataProvider` | DataProvider của donor i7-1065G7, sai CPU; `SSDT-PLUG` + XCPM đủ |
| `HibernationFixup` | `HibernateMode=None`, không dùng |
| `HoRNDIS` | USB tethering Android, không cần |
| `YogaSMC` | S145 không phải Yoga |
| `RTCMemoryFixup` | Không có cấu hình/boot-arg tương ứng |
| `VoodooI2CSynaptics` | Sai protocol (RMI4) cho `ELAN0633`/`SYNA2B61` (I2C-HID) |
| `VoodooI2C/…/VoodooInput.kext` | Trùng bundle id với VoodooInput của PS2 |

### 2.2. Wi-Fi stack — có căn cứ

Bốn file `AMFIPass`, `IOSkywalkFamily`, `IO80211FamilyLegacy`, `RTL88WiFi`
được đối chiếu SHA-256 với repo chính thức `X1REN41L/RTL88WiFi` và **khớp
100%**:

```
AMFIPass               4c35bc19…9ca884
IOSkywalkFamily        10e9bf66…8eba2b
IO80211FamilyLegacy    ac2dc15b…e73894
RTL88WiFi              23befe81…9c4c77
```

Cấu hình đúng theo `docs/opencore-wifi-snippet.plist` của dự án:

- `Kernel → Add`: 4 kext, `MinKernel 23.0.0`.
- `Kernel → Block`: `com.apple.iokit.IOSkywalkFamily`, `Strategy=Exclude`,
  `MinKernel 23.0.0`, **Enabled=true** (EFI cũ để `false` — đây là lỗi).
- `SecureBootModel=Disabled`.
- SIP có thể để bật (`csr-active-config=00000000`), không cần boot-arg.

Dự án ghi **verified trên Sonoma 14.8.9** (đúng bản đang cài) với
RTL8821CE; RTL8822CE `10ec:c82f` được **supported, cần báo cáo thêm**.
Vì vậy Wi-Fi được đánh giá **A (tĩnh)**, chưa phải **C (boot-test)**.

## 3. ACPI (8 SSDT)

| SSDT | Nội dung | Vì sao cần |
|---|---|---|
| `SSDT-PLUG.aml` | `plugin-type=1` cho `\_SB.PR00` | CPU power management |
| `SSDT-EC.aml` | EC giả `ACID0001`; chỉ override `EC0._STA` nếu chưa có | AppleACPIEC |
| `SSDT-USBX.aml` | `kUSB*` power properties | USB power |
| `SSDT-PNLF.aml` | `PNLF` (`APP0002`) | backlight cho WhateverGreen |
| `SSDT-SBUS-MCHC.aml` | `MCHC` + `SBUS.BUS0` | AppleSMBus |
| `SSDT-RTCAWAC.aml` | `STAS=1` khi Darwin | dùng RTC thay AWAC |
| `SSDT-HPET.aml` | `HPET._CRS/_STA` gọi `XCRS/XSTA` có sẵn | tránh IRQ conflict |
| `SSDT-ALS0.aml` | `ALS0` (`ACPI0008`) | SMCLightSensor |

### 3.1. Đã bỏ

| File/patch | Lý do |
|---|---|
| `SSDT-XOSI.aml` | Firmware `ssdt17` đã định nghĩa `XOSI`; thêm nữa là trùng method |
| `_OSI→XOSI` patch | DSDT không còn `_OSI` (0 lần), gọi `XOSI` 11 lần |
| `PNLF→XNLF` patch | DSDT không có `PNLF` |
| `_STA→XSTA`, `_CRS→XCRS`, HPET renames | DSDT đã có `XSTA`/`XCRS`; pattern không khớp |
| IRQ patches (IPIC/RTC/TIMR) | pattern không khớp |
| `DMAR.aml` + DMAR delete | OEM/TableId thật không khớp `EDK2    ` |
| `SSDT-MEM2.aml` | hack `PNP0C02`/UARB của donor |
| `SSDT-PMC.aml` | không cần cho laptop Ice Lake |
| `SSDT-Audio.aml` | `layout-id` đã nằm trong `DeviceProperties` |

## 4. UEFI Drivers (5)

| Driver | Vai trò |
|---|---|
| `OpenRuntime.efi` | bắt buộc |
| `OpenCanopy.efi` | picker đồ họa |
| `OpenHfsPlus.efi` | đọc HFS+ (Recovery/installer) |
| `OpenLinuxBoot.efi` | entry Linux (autodetect, không ghi nvme0n1) |
| `ResetNvramEntry.efi` | entry “Reset NVRAM” trong picker |

Không dùng `AudioDxe.efi` (không cần boot chime), không dùng driver donor
`HfsPlus.efi` (thay bằng bản chính thức `OpenHfsPlus.efi`).

## 5. DeviceProperties

| Thiết bị | Thuộc tính chính |
|---|---|
| iGPU `PciRoot(0x0)/Pci(0x2,0x0)` | `AAPL,ig-platform-id=0x8A520000`, `device-id=0x8A52`, các fix WEG (backlight, HDMI, DBUF, DVMT), `igfxfw=2` |
| Audio `PciRoot(0x0)/Pci(0x1F,0x3)` | `layout-id=13`, `hda-gfx=onboard-1` |
| NVMe `PciRoot(0x0)/Pci(0x1D,0x4)/Pci(0x0,0x0)` | `built-in`, `pci-aspm-default` |
| Wi-Fi `PciRoot(0x0)/Pci(0x1D,0x0)/Pci(0x0,0x0)` | `model`, `pci-aspm-default` |
| USB `PciRoot(0x0)/Pci(0x14,0x0)` | `model`, `device_type` |

Đã bỏ khỏi iGPU:

- `framebuffer-unifiedmem=0xFFFFFFFF` (4 GB VRAM trên máy 4 GiB RAM).
- `enable-cfl-backlight-fix` (Coffee Lake).

Giữ `device-id=0x8A52` vì macOS không có ID `0x8A56` (UHD G1) trong driver
Ice Lake; đây là cách spoof phổ biến cho i3-1005G1.

**Cảnh báo:** các thuộc tính `framebuffer-con1/con2-*`,
`enable-lspcon-support`, `enable-hdmi20` được kế thừa từ EFI donor và
**chưa được xác minh** cho S145 (máy chỉ có 1 cổng HDMI 1.4b). Nếu HDMI
không lên hình, đây là nhóm cần chỉnh đầu tiên.

## 6. Boot arguments

```
-v keepsyms=1 debug=0x100 msgbuf=1048576
igfxonln=1 -noDC9 darkwake=0 TSC_sync_margin=0 -vi2c-force-polling
```

| Arg | Mục đích |
|---|---|
| `-v` | verbose (cần cho lần boot đầu) |
| `keepsyms=1`, `debug=0x100` | giữ symbol, không reboot khi panic |
| `msgbuf=1048576` | log buffer lớn |
| `igfxonln=1` | ép iGPU online (WEG) |
| `-noDC9` | tránh lỗi display power state trên Ice Lake |
| `darkwake=0` | tránh wake không mong muốn |
| `TSC_sync_margin=0` | đi với CpuTscSync |
| `-vi2c-force-polling` | thử touchpad nếu interrupt không hoạt động |

Không cần `-amfipassbeta` cho 14.8.9 (theo tài liệu RTL88WiFi).

## 7. Ma trận tính năng

| Tính năng | Cấu hình | Bằng chứng | Mức |
|---|---|---|---|
| macOS hiện trong picker | APFS NXSB repair + OpenCore trên sda1 | phân tích APFS + OcApfsLib | **A**, chưa **C** |
| macOS boot | OpenCore 1.0.6 + SMBIOS MBP16,2 | cấu hình | **A**, chưa **C** |
| Tăng tốc đồ họa iGPU | WEG + `0x8A52` | PCI ID thực tế | **A/B**, chưa **C** |
| Màn hình trong | WEG + `SSDT-PNLF` | panel EDID | **A/B**, chưa **C** |
| HDMI | WEG `con1/con2` (donor) | chưa có | **A**, rủi ro |
| Độ sáng | `SSDT-PNLF` + WEG + BrightnessKeys | — | **A**, chưa **C** |
| Audio loa trong/mic | AppleALC `layout-id 13` | Linux **không thấy** codec analog | **A**, chưa **C** |
| Audio HDMI | AppleALC | codec#2 HDMI | **A/B**, chưa **C** |
| Wi-Fi | RTL88WiFi + AMFIPass + Skywalk | hash khớp repo; dự án verified 14.8.9 (8821CE), 8822CE supported | **A**, chưa **C** |
| Bluetooth | không có driver | USB ID `0bda:c02f` | **không hỗ trợ** |
| Webcam | USB UVC | USB ID `04f2:b624` | **B**, chưa **C** |
| Touchpad | VoodooI2C + VoodooI2CHID | Linux **không thấy** thiết bị | **A**, chưa **C** |
| Bàn phím trong | VoodooPS2 | PS/2 thực tế | **B**, chưa **C** |
| Pin | ACPIBatteryManager + ECEnabler | Linux báo **battery absent** | **A**, vấn đề phần cứng |
| Sleep/wake | cấu hình ACPI | — | **A**, chưa **C** |
| USB | USBMap 15 cổng | topology ACPI + Linux | **A/B**, chưa **C** |
| NVMe | NVMeFix | thiết bị thực tế | **B**, chưa **C** |
| SATA | AHCI native | thiết bị thực tế | **B**, chưa **C** |
| Ethernet | không có | `lspci` | **không có phần cứng** |
| iServices | SMBIOS + ROM = MAC wlan0 | MAC khớp | **A**, chưa **C** |

## 8. Rủi ro và cách xử lý

| Rủi ro | Mức | Cách xử lý |
|---|---|---|
| Ghi block 0 APFS sai | Cao | backup block 0; script kiểm tra block 202 hợp lệ + cùng xid trước khi ghi; rollback bằng `dd` |
| Wi-Fi stack gây panic | Trung bình | dự án verified 14.8.9; nếu panic, boot an toàn và tắt 4 kext + Block |
| HDMI/connector donor sai | Trung bình | chỉ ảnh hưởng HDMI; màn hình trong là connector 0 |
| Audio analog không hoạt động | Trung bình | do SoundWire; cần thử layout khác hoặc chấp nhận không có audio analog |
| Touchpad không có trong Linux | Trung bình | kiểm tra BIOS/EC; nếu BIOS tắt thì bật lại |
| Pin không báo | Trung bình | kiểm tra pin vật lý/EC trước khi kết luận kext |
| Boot lần đầu panic | Trung bình | giữ `-v`, `keepsyms`, có USB boot dự phòng |

## 9. Kết luận

- Cấu hình **tĩnh hợp lệ** (`ocvalidate` 1.0.6: no issues), kext dependency
  đúng, ACPI không còn patch nguy hiểm, Wi-Fi stack đúng phiên bản.
- **Chưa có bất kỳ boot-test nào** trên macOS. Không thể tuyên bố Wi-Fi,
  audio, touchpad, pin, sleep hay acceleration “đã hoạt động”.
- Điều kiện tiên quyết để kiểm chứng: sửa APFS block 0 + triển khai EFI lên
  `/dev/sda1` + boot thử.
