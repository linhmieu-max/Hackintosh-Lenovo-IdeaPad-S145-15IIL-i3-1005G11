# BÁO CÁO SỬA CHỮA Ổ /dev/sda — 2026-12-01

## 1. Thiết bị

| Mục | Giá trị |
|---|---|
| Model | SUNEAST SSD SE800 mSATA 256GB |
| Serial | 09252220O0235 |
| Firmware | **Q1205B** (ATA-9 / ACS-2, SATA 3.2) |
| Dung lượng | 256.060.514.304 byte (238,5 GiB) |
| Giờ hoạt động | 4.763 h / 7.302 lần bật máy |
| Phân vùng | `sda1` 200 MB vfat (EFI/OpenCore) · `sda2` 238,3 GB APFS (macOS) |
| Kết nối | SATA trong máy (Intel Ice Lake-LP AHCI `8086:34d3`), link 6.0 Gbps |

## 2. Triệu chứng ban đầu

- Kernel lặp vô hạn: `ata1: reset failed`, `ata1: hardreset failed`, `SATA link down`.
- Mọi lệnh đọc (`smartctl`, `blkid`, `dd`) bị treo ở trạng thái D (uninterruptible).
- Lỗi I/O: `hostbyte=DID_BAD_TARGET`, `Buffer I/O error on dev sda1`.
- Log quyết định:

```
ata1.00: exception Emask 0x52 SAct 0x200 SErr 0x5090c00 action 0xe frozen
ata1.00: irq_stat 0x08000000, interface fatal error
ata1: SError: { Proto HostInt PHYRdyChg 10B8B TrStaTrns DevExch }
ata1.00: failed command: READ FPDMA QUEUED
```

Đây là lỗi **tầng vật lý/đường truyền SATA** (mất đồng bộ PHY, lỗi giải mã 10B8B,
thiết bị trao đổi lại trên bus), **không phải** lỗi sector hay lỗi firmware.

## 3. Chẩn đoán sau khi khôi phục link

| Chỉ số SMART | Giá trị | Đánh giá |
|---|---|---|
| Overall-health | **PASSED** | OK |
| Reallocated_Sector_Ct | 0 | NAND sạch |
| Current_Pending_Sector | 0 | Không có sector chờ |
| Offline_Uncorrectable | 0 | Không có sector hỏng |
| Program/Erase_Fail | 0 / 0 | OK |
| **UDMA_CRC_Error_Count** | **65** | **Lỗi CRC trên cáp/đầu nối SATA** |
| Temperature | 41–47 °C | Bình thường |
| Phy Event Counters | ICRC = 0, COMRESET = 3 | Khớp với các lần reset link |

→ Ổ và chip nhớ **khỏe**; 65 lỗi CRC là dấu hiệu kinh điển của **tiếp xúc
đầu nối / cáp / adapter mSATA→SATA chập chờn**, trùng khớp với lỗi PHY.

## 4. Việc đã thực hiện

1. **Khởi tạo lại controller SATA** (`ahci` unbind/bind). Lệnh unbind bị kẹt do
   EH của libata đã wedge; sau khi khởi động lại máy, link lên lại **6.0 Gbps**.
2. **Sửa filesystem EFI** `sda1`:
   - `fsck.vfat -n` phát hiện **dirty bit** (do ổ rớt giữa chừng) và lệch 1 byte
     boot-sector backup.
   - Sao lưu raw 200 MB → `~/sda1_EFI_backup_2026-12-01.img`.
   - `fsck.vfat -a`: thu hồi cluster mồ côi, xóa dirty bit, ghi thay đổi.
   - Kiểm tra lại: **sạch, 245 file**, cây `EFI/OC` (OpenCore) còn nguyên.
3. **Test ghi/đọc thực tế**: ghi 32 MB ngẫu nhiên vào `sda1`, sync, xóa cache,
   đọc lại → **MD5 khớp (PASS)**; đã xóa file test.
4. **Quét đọc toàn bộ ổ** (238 GiB, direct I/O): **256.060.514.304 byte,
   514 MB/s, 8 phút 18 giây, 0 lỗi, 0 timeout**. Link giữ 6.0 Gbps suốt quá trình.
5. **SMART short self-test**: `Completed without error`.
6. **Bật giám sát**: `smartd` đã enable + start, theo dõi cả `sda` và `nvme0`.
7. **Không ghi gì vào `sda2` (APFS)** — mọi thao tác trên phân vùng macOS chỉ là đọc.

## 5. Về firmware (theo yêu cầu)

**Không flash firmware.** Lý do:

- SUNEAST **không công bố file firmware** cho SE800 (các bản thấy trên mạng là
  S0424A0 / SBFQ61L3 / 030fAA20 cho lô khác, không tương thích Q1205B).
- `fwupd` không nhận ổ này (chỉ thấy BIOS/CPU/SPI).
- `hdparm --fwdownload` chạy được về mặt kỹ thuật (`DOWNLOAD_MICROCODE` có hỗ
  trợ) nhưng **flash sai ảnh là brick ổ vĩnh viễn**, không cứu được dữ liệu.
- Triệu chứng là **lỗi link/CRC**, firmware không sửa được; SMART xác nhận NAND
  và firmware hiện tại đang hoạt động bình thường (health PASSED, self-test OK).

## 6. Kết quả & rủi ro còn lại

**Đã sửa được (phần mềm):**
- Link SATA hoạt động lại 6.0 Gbps, không còn vòng lặp reset.
- Filesystem EFI hết dirty, đọc/ghi/kiểm tra toàn ổ đều sạch.
- Có giám sát SMART tự động.

**Chưa sửa được (phần cứng):**
- Nguyên nhân gốc là **tiếp xúc vật lý chập chờn** trên đường SATA. Sự cố có thể
  tái phát (đặc biệt khi máy bị rung/va chạm hoặc nóng lên).

**Khuyến nghị:**
1. Tắt máy, **tháo và cắm lại** ổ/adapter mSATA→SATA, vệ sinh chân tiếp xúc;
   nếu vẫn tái phát thì **thay adapter** (rẻ) hoặc dùng luôn hộp USB RTL9201.
2. Giữ backup: ảnh EFI tại `~/sda1_EFI_backup_2026-12-01.img`; dữ liệu APFS nên
   sao lưu sang ổ khác trước khi cài lại macOS.
3. Nếu sự cố lặp lại: thêm vào `/boot/refind_linux.conf` tùy chọn
   `libata.force=3.0G,noncq` (hoặc `1.5G`) để giảm tốc link — đánh đổi tốc độ lấy
   độ ổn định.
4. Chạy **First Aid** cho APFS trong macOS Recovery (Linux không có `fsck.apfs`).
5. Theo dõi `journalctl -k | grep ata1` và `smartctl -A /dev/sda` (cột
   UDMA_CRC_Error_Count); nếu con số 65 tăng tiếp → thay cáp/adapter ngay.
