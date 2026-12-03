# HARDWARE_REPORT — Lenovo IdeaPad S145-15IIL (81W8)

> Nguồn dữ liệu: đọc trực tiếp từ Linux đang chạy trên chính máy này
> (`lspci`, `lsusb`, `lsusb -t`, DMI, sysfs, EDID, ACPI DSDT/SSDT) và
> container APFS trên `/dev/sda2`. Không dùng thông số của EFI donor
> (IdeaPad 3 / i7-1065G7) để mô tả máy.

## 1. Nhận dạng máy

| Mục | Giá trị | Nguồn |
|---|---|---|
| Hãng / model | LENOVO / IdeaPad S145-15IIL | DMI |
| Machine type | 81W8 | DMI |
| Mainboard | LNVNB161216 | DMI |
| BIOS | LENOVO DKCN55WW, 2022-05-24 | DMI |
| Embedded Controller | 1.55 | DMI |
| CPU | Intel Core i3-1005G1 (Ice Lake-U), 2C/4T, 1.20 GHz, 4 MB L3 | `lscpu` |
| iGPU | Intel UHD Graphics G1 (Ice Lake, 32 EU), `8086:8a56` rev 07 | `lspci` |
| RAM | 4 GiB — 1× Samsung `M471A5244CB0-CTD` DDR4-2667 SODIMM, slot 2 trống | DMI |
| Màn hình | BOE `NT156FHM-N61`, 15.6" 1920×1080 | EDID trong EFI cũ |
| Ổ macOS | SUNEAST SSD SE80 238.5 GB, SATA (`/dev/sda`) | `lsblk` |
| Ổ Linux | SCY SMSV8HG25600D 256 GB, NVMe (`/dev/nvme0n1`) | `lsblk` |
| Ethernet | **không có** | `lspci` |

## 2. PCI devices (thực tế)

| Bus:Dev | Thiết bị | PCI ID | Ghi chú |
|---|---|---|---|
| 00:00.0 | Host bridge | `8086:8a02` | Ice Lake |
| 00:02.0 | VGA / iGPU | `8086:8a56` | UHD Graphics G1 |
| 00:04.0 | Thermal / power | `8086:8a03` | |
| 00:14.0 | xHCI USB 3.1 | `8086:34ed` | 12 cổng USB2 + 6 cổng USB3 |
| 00:14.2 | DRAM controller | `8086:34ef` | |
| 00:15.0 | I2C #0 | `8086:34e8` | |
| 00:15.1 | I2C #1 | `8086:34e9` | touchpad `TPD0` nằm ở đây |
| 00:16.0 | Intel ME | `8086:34e0` | |
| 00:17.0 | SATA AHCI | `8086:34d3` | ổ macOS |
| 00:1d.0 | PCIe root port #9 | `8086:34b0` | Wi-Fi |
| 00:1d.4 | PCIe root port #13 | `8086:34b4` | NVMe |
| 00:1f.0 | LPC / ISA bridge | `8086:3482` | |
| 00:1f.3 | Audio (Ice Lake SST) | `8086:34c8` | `HDAS` |
| 00:1f.4 | SMBus | `8086:34a3` | `SBUS` |
| 00:1f.5 | SPI | `8086:34a4` | |
| 01:00.0 | Wi-Fi | `10ec:c82f` | RTL8822CE |
| 06:00.0 | NVMe | `1f03:2269` | SM2269XT |

## 3. USB thực tế

`lsusb -t` cho thấy xHCI có **12 cổng USB2** (bus 1) và **6 cổng USB3** (bus 2).

| Cổng Linux | Thiết bị | USB ID | Ghi chú |
|---|---|---|---|
| Bus 1 Port 1 | Chuột quang ngoài | `093a:2510` | USB-A |
| Bus 1 Port 2 | Bàn phím USB ngoài | `04d9:1603` | USB-A |
| Bus 1 Port 5 | Webcam Chicony | `04f2:b624` | nội bộ |
| Bus 1 Port 10 | Bluetooth RTL8822CE | `0bda:c02f` | nội bộ |

Bàn phím trong (PS/2) hiện là `AT Translated Set 2 keyboard`.

### 3.1. Bản đồ cổng theo ACPI

DSDT định nghĩa `XHC.RHUB` với các cổng sau (`_ADR`, `_UPC`, `_PLD`):

| Cổng | `_ADR` | `_UPC[0]` (connectable) | `_UPC[1]` (connector) | `_PLD` group | Kết luận |
|---|---|---|---|---|---|
| HS01 | 1 | 0xFF | 0 (Type-A) | 1 | USB-A #1 (USB2) |
| HS02 | 2 | 0xFF | 0 (Type-A) | 2 | USB-A #2 (USB2) |
| HS03 | 3 | 0 | 0 | — | không dùng |
| HS04 | 4 | 0 | 0 | — | không dùng |
| HS05 | — | (không có node) | — | — | webcam (Linux port 5) |
| HS06 | 6 | 0xFF | 0xFF | 4 | nội bộ |
| HS07 | 7 | 0 | 0 | — | không dùng |
| HS08 | 8 | 0xFF | 0xFF | 3 | nội bộ |
| HS09 | 9 | 0xFF | 0 (Type-A) | 6 | cổng/thiết bị nội bộ |
| HS10 | 10 | 0xFF | 0xFF | 7 | Bluetooth |
| HS11 | 11 | 0 | 0 | — | không dùng |
| HS12 | 12 | 0 | 0 | — | không dùng |
| SS01 | 13 | 0xFF | 3 (USB3-A) | 2 | USB3-A #2 |
| SS02 | 14 | 0xFF | 3 (USB3-A) | 1 | USB3-A #1 |
| SS03–SS06 | 15–18 | 0 | 0 | — | không dùng |

Hai cổng USB-A là cặp USB2 + USB3: (HS01, SS02) và (HS02, SS01) theo
`_PLD` group. `USBMap.kext` trong `EFI_REBUILT` được dựng lại đúng theo
bảng này (xem `COMPATIBILITY_REPORT.md`).

## 4. Audio

- Controller: `8086:34c8` — Intel Ice Lake Smart Sound Technology (SST), `HDAS` tại `00:1f.3`.
- Linux chỉ thấy **codec#2 "Intel Icelake HDMI"**; **không thấy codec analog Realtek**.
- DSDT có `HDAS._DSM` trả về NHLT và một device `SNDW` (`_ADR 0x40000000`,
  `_CID PRP00001/PNP0A05`) → máy dùng kiến trúc SoundWire cho audio analog.
- Hệ quả: `layout-id 13` (kế thừa từ EFI cũ) **chưa được xác minh**. Nếu
  analog codec thực sự nằm trên SoundWire, AppleALC/macOS sẽ không điều
  khiển được loa trong và micro; HDMI audio có thể vẫn hoạt động.

## 5. Wi-Fi / Bluetooth

| Mục | Giá trị |
|---|---|
| Wi-Fi | Realtek RTL8822CE, PCI `10ec:c82f`, `01:00.0` |
| Bluetooth | Realtek RTL8822CE USB, `0bda:c02f`, USB port 10 |
| Driver macOS Wi-Fi | `RTL88WiFi` 1.0.0 (X1REN41L), hỗ trợ `10ec:c82f`, kèm `AMFIPass` + `IOSkywalkFamily` + `IO80211FamilyLegacy` |
| Driver macOS BT | **không có** — Bluetooth RTL8822CE không có kext macOS đáng tin cậy |

## 6. Touchpad / bàn phím

- ACPI: `TPD0` nằm dưới `I2C1` (`8086:34e9`).
- `TPD0._STA` trả về 0 khi `TPTY == 0`.
- `TPD0._INI` gán `_HID` động: `ELAN0633` khi `TPTY = 1`, `SYNA2B61` khi `TPTY = 2`.
- Linux: **không có i2c client**, không có input device touchpad → trên máy
  này `TPTY` đang là 0 (touchpad bị tắt trong BIOS, không nối, hoặc firmware
  không bật).
- Kết luận: touchpad **chưa xác minh**. `VoodooI2C` + `VoodooI2CHID` được
  đưa vào vì cả `ELAN0633` và `SYNA2B61` đều là I2C-HID; nếu BIOS đang tắt
  touchpad thì không kext nào cứu được.

## 7. Pin / EC

- ACPI có `BAT0` dưới `EC0` (`\_SB.PCI0.LPCB.EC0`), `EC0` có `_STA` (`ECON`).
- Linux: `ACPI: battery: Slot [BAT0] (battery absent)`, chỉ có `ADP0`.
- Hệ quả: macOS sẽ không thấy pin. Đây là vấn đề **phần cứng/EC**, không
  phải lỗi EFI. Cần kiểm tra pin có được cắm hay không trước khi kết luận
  `ACPIBatteryManager` hỏng.

## 8. ACPI / DSDT facts quan trọng

| Thành phần | Trạng thái thực tế | Ảnh hưởng |
|---|---|---|
| CPU | `Processor (PR00..PR08)` | dùng `SSDT-PLUG` (`\_SB.PR00`) |
| `STAS` | có, điều khiển AWAC/RTC | `SSDT-RTCAWAC` đặt `STAS=1` cho Darwin → dùng RTC |
| `AWAC` | có | bị tắt khi `STAS=1` |
| `RTC` | có | đường RTC cho macOS |
| `HPET` | đã có sẵn `XSTA`/`XCRS` | `SSDT-HPET` gọi trực tiếp, **không cần rename** |
| `XOSI` | firmware `ssdt17` đã định nghĩa; DSDT gọi `XOSI` 11 lần, `_OSI` 0 lần | **không được** patch `_OSI→XOSI`, **không** thêm `SSDT-XOSI` |
| `PNLF` | **không có** trong DSDT | cần `SSDT-PNLF` |
| `MCHC` / `SBUS.BUS0` | **không có** | cần `SSDT-SBUS-MCHC` |
| `ALS0` | không có | `SSDT-ALS0` (stub) + `SMCLightSensor` |
| `EC0` | có `_STA` | `SSDT-EC` chỉ thêm EC giả `ACID0001`, không override `_STA` |

## 9. Mức xác minh phần cứng

| Hạng mục | Mức |
|---|---|
| CPU, iGPU ID, RAM, PCI, USB topology, audio controller, Wi-Fi/BT ID | **Đã xác minh từ phần cứng (Linux)** |
| Panel, EDID | **Đã xác minh** (EDID) |
| APFS container/volume | **Đã xác minh** (đọc trực tiếp) |
| Touchpad hoạt động | **Chưa xác minh** — Linux không thấy thiết bị |
| Pin | **Chưa xác minh** — Linux báo battery absent |
| Audio analog | **Chưa xác minh** — chỉ thấy codec HDMI |
| Wi-Fi/BT hoạt động trong macOS | **Chưa boot-test** |
| Sleep/wake, brightness, acceleration | **Chưa boot-test** |
