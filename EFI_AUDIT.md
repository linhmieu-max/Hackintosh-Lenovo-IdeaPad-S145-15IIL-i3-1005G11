# EFI_AUDIT — vì sao OpenCore Picker chỉ hiện Linux, không hiện macOS

> Mọi kết luận dưới đây dựa trên dữ liệu đọc được từ chính máy: NVRAM, GPT,
> nội dung các ESP, DSDT/SSDT, và container APFS trên `/dev/sda2`.
> Không có suy đoán nào được trình bày như “đã kiểm chứng bằng boot thật”.

## 0. Kết luận ngắn

| # | Nguyên nhân | Bằng chứng | Mức |
|---|---|---|---|
| 1 | **APFS container bị OpenCore từ chối** vì superblock NXSB ở block 0 có checksum Fletcher64 sai và các trường checkpoint bị zero | đọc trực tiếp `/dev/sda2`: block 0 sai checksum, block 202 (cùng xid 1501) hợp lệ; OpenCore 1.0.6 `OcApfsLib` verify checksum và trả `EFI_UNSUPPORTED` | **Đã xác minh từ dữ liệu** |
| 2 | **OpenCore nằm sai ESP**: OpenCore.efi chỉ có trên `nvme0n1p1` (ESP Linux), còn `/dev/sda1` (ESP macOS) **rỗng**; entry NVRAM `Boot0001` trỏ tới partition không tồn tại | `find /boot/EFI/OC`, `/dev/sda1` rỗng, `efibootmgr -v`, log OpenCore ghi vào `/boot` | **Đã xác minh từ dữ liệu** |
| 3 | **Cấu hình ACPI cũ sai/nguy hiểm**: patch `_OSI→XOSI` + `SSDT-XOSI` trùng với `XOSI` có sẵn trong firmware; `PNLF→XNLF`, rename HPET, DMAR delete không khớp; `SSDT-MEM2` | DSDT gọi `XOSI` 11 lần, `_OSI` 0 lần; `ssdt17.dat` định nghĩa `XOSI`; quét byte cho thấy các patch rename không khớp | **Đã xác minh từ dữ liệu** |

Nguyên nhân **trực tiếp** khiến macOS không xuất hiện là **#1**. Nguyên nhân
**#2** làm cấu trúc boot không ổn định và khiến việc sửa EFI không có tác
dụng đúng chỗ. Nguyên nhân **#3** không trực tiếp làm mất entry macOS nhưng
làm EFI cũ không đáng tin và có thể gây lỗi ACPI về sau.

## 1. Chuỗi boot thực tế

### 1.1. NVRAM

```
BootOrder = 0000,0001

Boot0000* rEFInd
    HD(nvme0n1p1, GPT dbf3baaa-6b3d-4b5a-a0df-f9edb6ba4a8d)
    \EFI\refind\refind_x64.efi                     -> hợp lệ

Boot0001* OpenCore
    HD(3, GPT c26f1f9e-f9fe-48aa-a45e-24f41f9d66ac)
    \EFI\OC\OpenCore.efi                           -> KHÔNG tồn tại

Boot0080* macOS
    HD(sda2, GPT a655fce9-39a1-e340-9a50-82d03dd8912b)
    \44FCC3D2-D77E-4012-93C4-D07BE9F7DE87\System\Library\CoreServices\boot.efi
                                                   -> hợp lệ
```

- `a655fce9-39a1-e340-9a50-82d03dd8912b` là dạng **mixed-endian** của
  PARTUUID `e9fc55a6-a139-40e3-9a50-82d03dd8912b` = `/dev/sda2`.
  Vậy `Boot0080` trỏ đúng vào Preboot của macOS.
- `c26f1f9e-…` không phải PARTUUID của bất kỳ partition nào trên `/dev/sda`
  hay `/dev/nvme0n1`; cả hai ổ cũng không có partition số 3. `Boot0001` là
  entry chết.

### 1.2. Nội dung các ESP

| ESP | Nội dung |
|---|---|
| `/dev/sda1` (200 MB, vfat, LABEL `EFI`, UUID `67E3-17ED`) | **rỗng** (chỉ có `.` và `..`) |
| `/dev/nvme0n1p1` = `/boot` (2 GB, vfat) | `EFI/refind/`, `EFI/OC/` đầy đủ (OpenCore.efi, Config.plist, ACPI, Kexts, Drivers…), **không có** `EFI/BOOT/BOOTx64.efi`; kernel/initramfs Linux ở root |

Bằng chứng OpenCore thực sự chạy từ `nvme0n1p1`: OpenCore ghi log ra ESP
mà nó được nạp. Trong `/boot` có `opencore-2026-11-28-095744.txt`
(256 KB, do OpenCore tạo). Như vậy OpenCore.efi đang được nạp từ ESP Linux,
không phải ESP macOS.

Cơ chế nạp cụ thể (F12 “boot from file”, rEFInd, hay entry firmware còn sót)
không thể chứng minh tuyệt đối từ Linux, nhưng **vị trí file** và **log**
đủ để kết luận: EFI đang dùng nằm trên `nvme0n1p1`, không phải `sda1`.

### 1.3. rEFInd

`/boot/EFI/refind/refind.conf`:

```
timeout 20
use_nvram false
dont_scan_files /EFI/OC/OpenCore.efi,/EFI/BOOT/BOOTx64.efi
menuentry "OpenCore" {
    volume c26f1f9e-f9fe-48aa-a45e-24f41f9d66ac
    loader /EFI/OC/OpenCore.efi
}
```

- `menuentry "OpenCore"` trỏ tới volume không tồn tại → entry chết.
- `dont_scan_files` đã chặn rEFInd tự quét OpenCore → **không có vòng lặp**
  nếu sau này OpenCore và rEFInd nằm cùng ESP.
- rEFInd hiện là boot entry đầu tiên (`Boot0000`), nên máy vào rEFInd trước.

## 2. APFS — nguyên nhân trực tiếp

### 2.1. Thông tin container

| Trường | Giá trị |
|---|---|
| Container UUID | `400ec6c0-308d-e745-be3c-575896fe990d` |
| Block size | 4096 |
| Total blocks | 62 463 564 (~238.3 GiB) |
| XID hiện tại | 1501 (block 202), `next_xid = 1502` |
| Checkpoint descriptor | base 1, 280 blocks; data base 281, 27 684 blocks |
| `efi_jumpstart` | `0xa55695` |

### 2.2. Block 0 hỏng, block 202 tốt

| | Block 0 (primary NXSB) | Block 202 (checkpoint NXSB) |
|---|---|---|
| Magic | `NXSB` | `NXSB` |
| XID | 1501 | 1501 |
| Fletcher64 | **SAI** | **ĐÚNG** |
| `xp_desc_index` / `xp_desc_len` | `0` / `0` | `200` / `2` |
| `xp_data_index` / `xp_data_len` | `0` / `0` | `16170` / `7` |
| `efi_jumpstart` | `0xa55695` | `0xa55695` |

Hai block chỉ khác nhau ở checksum và một số trường checkpoint/metadata
(0x88, 0x8c, 0x90–0x91, 0x94, 0x104, 0x3d8). Nói cách khác: **block 0 bị
ghi dở** (checksum được tính trước khi các trường checkpoint bị zero),
trong khi bản copy trong checkpoint area vẫn nguyên vẹn.

`apfsutil` cũng xác nhận:

```
WARNING: block 0 checksum invalid, relying on checkpoint scan
```

### 2.3. Vì sao OpenCore không thấy macOS

Trong OpenCore 1.0.6, `Library/OcApfsLib/OcApfsIo.c` →
`InternalApfsReadSuperBlock()` đọc block 0 và gọi `ApfsBlockChecksumVerify()`.
Nếu Fletcher64 không khớp, hàm trả `EFI_UNSUPPORTED`; container bị loại
**trước khi** OpenCore quét volume/Preboot. Vì vậy:

- Không có entry macOS trong picker.
- Không phải do `ScanPolicy` (đang `0`), không phải do `MinDate`/`MinVersion`
  (đang `-1`), không phải do `EnableJumpstart` (đang `true`).
- Không phải do Preboot thiếu file — Preboot hoàn toàn hợp lệ.

### 2.4. Các volume APFS (đọc trực tiếp)

| # | Role | UUID | Tên | Dung lượng | FileVault |
|---|---|---|---|---|---|
| 0 | Data | `44FCC3D2-D77E-4012-93C4-D07BE9F7DE87` | macOS - Dữ liệu | 16.5 GB | Không |
| 1 | Preboot | `40CA63B0-FF2D-42AD-959D-051D39D80871` | Preboot | 2.1 GB | Không |
| 2 | Recovery | `6D8A5E0B-E930-4203-B497-7AFDF3253CED` | Recovery | 1.2 GB | Không |
| 3 | System | `73CD264B-7C0E-44EB-A6EE-7ED1CE4D41F5` | macOS | 10.2 GB | Không |
| 4 | Update | `3B43F0F1-F00F-4ECE-8B40-917F73C00F93` | Update | 0.9 MB | Không |
| 5 | VM | `C7AAAAD5-D96B-4750-9912-2D637CC96402` | VM | 1.1 GB | Không |

System volume có snapshot `com.apple.os.update-0BCB8B2266E39A8D6605B14B96689D75F47FBA44CAB44BB135D7AE54896EB0BB`
(sealed system volume). Không có FileVault trên bất kỳ volume nào.

### 2.5. Preboot / boot files

| File | Kích thước | Trạng thái |
|---|---|---|
| `…/44FCC3D2-…/System/Library/CoreServices/boot.efi` | 723 512 B | có, hợp lệ |
| `…/44FCC3D2-…/System/Library/CoreServices/SystemVersion.plist` | 604 B | `macOS 14.8.9`, build `23J631` |
| `…/44FCC3D2-…/System/Library/CoreServices/PlatformSupport.plist` | có | hợp lệ |

Kết luận: **bản cài macOS còn nguyên vẹn**. Chỉ có superblock block 0 bị
hỏng; không cần cài lại, không cần xoá volume.

### 2.6. Cách sửa có căn cứ

Copy **block 202** (bản NXSB hợp lệ, cùng xid 1501) đè lên **block 0**
(4 KiB), sau khi backup block 0. Đây là thao tác ghi duy nhất vào
`/dev/sda2` và **chưa được thực hiện** — cần sự đồng ý của người dùng.
Script đã chuẩn bị: `EFI_REBUILT/tools/verify_apfs_nxsb.py` (chỉ đọc) và
`EFI_REBUILT/tools/repair_apfs_nxsb.sh` (ghi, có backup + rollback).

## 3. Cấu hình OpenCore cũ — những gì sai

Cấu hình cũ **vượt `ocvalidate` 1.0.6** (không lỗi cấu trúc), nhưng sai về
mặt chức năng. Đây là lý do không thể chỉ “sửa vài dòng” mà phải dựng lại.

### 3.1. ACPI

| Mục | Vấn đề | Kết quả |
|---|---|---|
| `SSDT-XOSI.aml` + patch `_OSI→XOSI` | Firmware `ssdt17` **đã** định nghĩa `XOSI`; DSDT gọi `XOSI` 11 lần, `_OSI` 0 lần | SSDT trùng method → nguy cơ `AE_ALREADY_EXISTS`; patch không có tác dụng |
| `PNLF→XNLF` (all tables) | DSDT không có `PNLF` | patch vô nghĩa; có thể phá `SSDT-PNLF` nếu thứ tự sai |
| `_STA→XSTA`, `_CRS→XCRS`, HPET renames | DSDT **đã** có `HPET.XSTA`/`XCRS`; quét byte cho thấy pattern không khớp | no-op, nhưng gây nhiễu |
| IRQ patches (IPIC/RTC/TIMR) | pattern không khớp DSDT thực tế | no-op |
| `DMAR.aml` + delete `OemTableId "EDK2    "` | DMAR thật có OEM `CORP`, ID `DMAR` | delete không bao giờ khớp; `DMAR.aml` thừa |
| `SSDT-MEM2.aml` | hack `PNP0C02`/UARB của donor | không cần cho máy này |
| `SSDT-PMC.aml` | dành cho desktop 300-series | không cần; NVRAM đã native |
| `SSDT-Audio.aml` | inject `layout-id 13` | trùng với `DeviceProperties`; đã gộp về `DeviceProperties` |

### 3.2. Kext

| Kext | Vấn đề |
|---|---|
| `CPUFriend` + `CPUFriendDataProvider` | DataProvider của donor (i7-1065G7), không khớp i3-1005G1 |
| `VoodooI2CSynaptics` | Sai protocol cho `ELAN0633`/`SYNA2B61` (I2C-HID) — đã thay bằng `VoodooI2CHID` |
| 2× `VoodooInput` (PS2 + I2C) | Trùng bundle id `me.kishorprins.VoodooInput` — đã bỏ bản trong VoodooI2C |
| `HibernationFixup` | `HibernateMode=None`, không dùng |
| `HoRNDIS` | USB tethering Android, không cần |
| `YogaSMC` | Máy không phải Yoga |
| `RTCMemoryFixup` | Không có cấu hình/boot-arg tương ứng; bỏ để giảm rủi ro |
| Wi-Fi stack (`AMFIPass`, `IOSkywalkFamily`, `IO80211FamilyLegacy`, `RTL88WiFi`) | **Block `com.apple.iokit.IOSkywalkFamily` bị `Enabled=false`** → stack không thể hoạt động đúng |
| `SMCSuperIO`, `SMCProcessor`, `SMCLightSensor` | Giữ, nhưng thiếu `VirtualSMC` plugin tương ứng trong một số cấu hình cũ |

### 3.3. USBMap

- 18 cổng, nhưng `port-count = 10`.
- Chỉ `HS01`, `HS02`, `HS05`, `HS09`, `HS10` bật; **SS01–SS06 bị tắt**.
- `HS05` không có node ACPI (nhưng Linux thấy webcam ở port 5).
- `HS01`/`HS02` bị gán connector 3 (USB3) dù là USB2 companion.
- Kết quả: hai cổng USB-A chỉ chạy USB2; USB3 không dùng được.

### 3.4. DeviceProperties

| Thuộc tính | Vấn đề |
|---|---|
| `framebuffer-unifiedmem = 0xFFFFFFFF` | Đặt 4 GB VRAM trên máy chỉ có 4 GiB RAM — sai |
| `enable-cfl-backlight-fix` | Chỉ dành cho Coffee Lake |
| Nhiều `framebuffer-con1/con2-*`, `enable-lspcon-support`, `enable-hdmi20` | Cấu hình connector/LSPCON của donor; **chưa xác minh** cho S145 (chỉ có 1 HDMI 1.4b) |
| EDID override | Đang bị comment (`#`), không hoạt động |

### 3.5. Quirks / Security / boot-args

| Mục | Cũ | Đánh giá |
|---|---|---|
| `XhciPortLimit` | `true` | Không còn tác dụng đúng trên Sonoma; có thể gây lỗi USB |
| `AppleXcpmForceBoost` | `true` | Ép turbo tối đa — nóng, không cần |
| `LapicKernelPanic` | `true` | Có thể panic khi có LAPIC interrupt |
| `BlacklistAppleUpdate` | `true` | Giữ `true` là đúng (chặn firmware update ngoài ý muốn) |
| `csr-active-config` | `0x00000803` | SIP bị tắt một phần; Wi-Fi stack hiện đại không cần |
| `-hbfx-disable-patch-pci` | có | Chỉ dùng cho HibernationFixup (đã bỏ) |
| `-vi2c-force-polling` | có | Chỉ hữu ích nếu VoodooI2C gặp lỗi polling; giữ để thử touchpad |

## 4. So sánh EFI cũ → `EFI_REBUILT`

| Hạng mục | EFI cũ | `EFI_REBUILT` |
|---|---|---|
| Vị trí | `nvme0n1p1` (ESP Linux) | `sda1` (ESP macOS) khi triển khai |
| OpenCore | 1.0.6 (hash chính thức) | 1.0.6 (hash chính thức) |
| ACPI Add | 13 file (gồm XOSI, MEM2, PMC, DMAR, Audio) | 8 SSDT cần thiết |
| ACPI Patch | 10 (đa số no-op/sai) | **0** |
| ACPI Delete | 1 (DMAR, không khớp) | **0** |
| Kext | 33 entry (nhiều donor/thừa) | 27 entry (đã kiểm tra dependency) |
| Wi-Fi | Có kext nhưng Block tắt | Có kext + Block bật đúng |
| USBMap | 18 cổng, port-count 10, SS tắt | 15 cổng, port-count 15, SS01/SS02 bật |
| iGPU | 4 GB VRAM, CFL fix | Bỏ 2 thuộc tính sai |
| Drivers | 5 (AudioDxe, HfsPlus donor…) | 5 (OpenRuntime, OpenCanopy, OpenHfsPlus, OpenLinuxBoot, ResetNvramEntry) |
| Linux entry | Không có | `OpenLinuxBoot` autodetect (không ghi vào nvme0n1) |
| rEFInd | Entry chết trong refind.conf | Giữ nguyên rEFInd; entry chainload **disabled** trong OpenCore |
| `ocvalidate` | Pass (1.0.6) | Pass (1.0.6) |

## 5. Điều kiện để macOS xuất hiện lại

1. **Sửa block 0 của APFS** (copy block 202 → block 0, có backup) — cần
   đồng ý riêng.
2. **Triển khai `EFI_REBUILT/EFI` lên `/dev/sda1`** — cần đồng ý riêng.
3. **Tạo entry NVRAM `OpenCore` trỏ `\EFI\OC\OpenCore.efi` trên `/dev/sda1`**
   và đặt `BootOrder` = OpenCore, rEFInd.
4. Boot thử; nếu macOS hiện trong picker thì bước 1 thành công. Chỉ khi đó
   mới có thể nói “macOS boot được”.

Cho đến khi bước 4 được thực hiện trên máy thật, mọi kết luận về macOS
(vào được hay không, acceleration, audio, Wi-Fi, sleep) chỉ là **static /
hardware-verified**, không phải **boot-tested**.
