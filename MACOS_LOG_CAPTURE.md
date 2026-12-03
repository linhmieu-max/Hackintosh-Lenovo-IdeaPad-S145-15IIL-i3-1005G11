# PHÂN TÍCH OPENCore + BỘ THU LOG macOS

Ngày: 2026-12-01 · Máy: IdeaPad S145-15IIL (`Mac-5F9802EFE386AA28`)

## 1. Bằng chứng từ log OpenCore (đọc trực tiếp trên ESP)

Các file `/mnt/opencore-*.txt` (256 KB, phần cuối đệm NUL).

### Lần boot 15:02:33 — vào installer/BaseSystem: THÀNH CÔNG
```
AAPL: #[EB|LIMG:FP] \44FCC3D2-D77E-4012-93C4-D07BE9F7DE87\System\Library\CoreServices\boot.efi
AAPL: #[EB.LD.LKC|R.2] <"boot\System\Library\KernelCollections\BootKernelExtensions.kc">
AAPL: #[EB.BST.FBS|RHPSZ] 229
AAPL: #[EB|LOG:EXITBS:START] 2026-12-01T15:02:37
```
→ OpenCore nạp và chạy `boot.efi` bình thường, bàn giao kernel thành công.

### Lần boot 15:05:49 — vào hệ thống đã cài: THIẾU ROOT HASH
```
AAPL: #[EB|LIMG:FP] \System\Library\CoreServices\boot.efi
AAPL: #[EB.OPT.LXF|F] <"\\System\\Library\\CoreServices\\com.apple.Boot.plist">
AAPL: #[EB.LD.OFS|OPEN!] Err(0xE) <"\\System\\Library\\CoreServices\\com.apple.Boot.plist">
AAPL: #[EB.LD.LKC|R.2] <"System\Library\KernelCollections\BootKernelExtensions.kc">
AAPL: #[EB.LD.LF|IN] 0 1 <"usr\\standalone\\OS.dmg.root_hash">
AAPL: #[EB.RH.LRH|P!] Err(0xE) <- EB.LD.LF
AAPL: #[EB.BST.FBS|!] Err(0xE) <- EB.RH.LRH
```
→ Không đọc được `usr/standalone/OS.dmg.root_hash` và `com.apple.Boot.plist`
trên volume hệ thống. Đây là dấu hiệu **volume macOS cài dở / thiếu file**,
rất khớp với việc ổ SATA rớt giữa lúc cài.

### Lần 15:07:34 — OpenCore báo
```
OC: Boot failed - Already started
OCB: StartImage failed - Already started
```
→ Không phải lỗi cấu hình. Nghĩa là ảnh boot đã được start rồi mà bị gọi
start lần nữa (chọn entry 2 lần / boot lặp sau thất bại).

### Kết luận
- Cấu hình OpenCore **không hỏng**: nó vẫn nạp `boot.efi`, đọc kernel collection,
  và `EXITBS:START` bình thường.
- Lỗi nằm **sau** OpenCore: volume macOS không đầy đủ, hoặc kext/ACPI ở giai đoạn kernel.
  Muốn biết chính xác phải có log kernel của macOS.

## 2. Vì sao không ghi thẳng vào APFS từ Linux

- Kernel Linux hiện tại **không có module `apfs`**, không có `apfs-fuse`.
- `apfs-fuse` (nếu cài) cũng **chỉ đọc**.
- Ghi mù vào `sda2` sẽ phá container APFS và mất luôn khả năng cứu dữ liệu.

→ Giải pháp: đặt bộ thu log trên **phân vùng EFI (FAT32)** — Linux đọc/ghi được,
macOS cũng đọc/ghi được — và để macOS tự ghi log ra đó.

## 3. Đã cài gì (trên `/dev/sda1`, thư mục `oc-logs/`)

| File | Chức năng |
|---|---|
| `collect.sh` | Thu log: `dmesg`, unified log lỗi/fault, log kernel, `ioreg`, `sysctl`, kext, `nvram -p`, `pmset`, panic `.panic/.ips`, disk info |
| `install.sh` | Cài thành LaunchDaemon `com.user.oclogs` (chạy lúc boot + mỗi 10 phút) |
| `uninstall.sh` | Gỡ bỏ |
| `README.txt` | Hướng dẫn |

Đặc điểm:
- Ghi ra `<EFI>/macos-logs/<timestamp>/`, có file `DONE` đánh dấu hoàn tất.
- Giữ 4 lần gần nhất, mỗi lần ~15–20 MB (EFI còn 177 MB trống).
- Nếu có USB FAT32 tên **`OCLOG`**, script tự ghi vào USB thay vì EFI
  → an toàn khi ổ SATA chết.
- Không sửa bất kỳ file nào trên APFS.

## 4. Cách dùng (trong macOS)

```bash
sudo bash /Volumes/EFI/oc-logs/install.sh
```

Sau đó khởi động lại vào Linux và đọc:

```bash
sudo mount /dev/sda1 /mnt
ls -lt /mnt/macos-logs/
less /mnt/macos-logs/<timestamp>/02-log-errors-boot.txt
```

## 5. Khuyến nghị

1. Cắm USB FAT32 tên `OCLOG` để log không phụ thuộc ổ đang lỗi.
2. Log OpenCore đã bật tối đa (`Target 0x43`, `AppleDebug`, `ApplePanic`,
   boot-args `-v keepsyms=1 debug=0x100`) — không cần chỉnh thêm.
3. Volume macOS thiếu root hash ⇒ nên chạy **First Aid** từ Recovery/Installer;
   nếu không sửa được thì **cài lại macOS**. Nhưng phải xử lý tiếp xúc SATA
   (xem `SSD_REPAIR_REPORT.md`) trước, nếu không sẽ hỏng lại.
