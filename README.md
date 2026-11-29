# Root máy "CPH2127" (Snapdragon bengal, ColorOS 11.1) khi không có firmware gốc

Hướng dẫn root một máy mang tên OPPO CPH2127 (chip Snapdragon, tên mã `bengal`, ColorOS 11.1 / Android 11) mà **không tìm được firmware gốc**, không vào được bootloader/recovery bằng phím, chỉ vào được **fastbootd** bằng `adb reboot fastboot`. Bootloader của máy đã được mở sẵn.

> Máy thử nghiệm là hàng chỉnh sửa (hiển thị 8/256 GB nhưng phần cứng thật 4/128 GB). Các bước dưới đây áp dụng được cho các máy tương tự, nhưng **mỗi máy khác nhau**. Tự chịu rủi ro, có thể hỏng máy.

## Ý tưởng chính

Không có `boot.img` gốc để patch, nên ta **lấy nó trực tiếp từ máy** bằng cách chạy một GSI qua DSU (DSU vẫn dùng `boot` thật của máy, và GSI userdebug cho `adb root`), `dd` các phân vùng ra rồi patch bằng Magisk (hoặc FolkPatch/APatch, xem mục bên dưới).

## Yêu cầu

- Bootloader đã mở (`fastboot getvar unlocked` ra `yes`).
- Máy có phân vùng động (có `super`) và chạy được DSU.
- Một GSI arm64 (A-only/A-B tùy máy, kiểm tra bằng Treble Info), ví dụ bản no-GMS.
- Máy thứ hai hoặc laptop làm host: ADB + fastboot (Termux `android-tools` và app fastboot qua OTG cũng được).
- Pin trên 50%.

## Các bước

### 1. Cài GSI bằng DSU
Dùng DSU Sideloader, chọn file `system.img` của GSI. Khi vào GSI, bật Tùy chọn nhà phát triển → **USB debugging**, **Gỡ lỗi với quyền root**, **Gỡ lỗi qua Wi-Fi**.

### 2. Kết nối adb và lấy quyền root
```
adb pair <IP>:<cổng ghép cặp>
adb connect <IP>:<cổng kết nối>
adb root
adb shell id        # phải ra uid=0(root)
```
Nếu `adb root` làm rớt kết nối, kết nối lại với cổng mới.

### 3. Sao lưu các phân vùng (đọc từ máy thật)
```
adb shell ls /dev/block/by-name/
adb shell dd if=/dev/block/by-name/boot of=/sdcard/boot.img
adb shell dd if=/dev/block/by-name/recovery of=/sdcard/recovery.img
adb shell dd if=/dev/block/by-name/vbmeta of=/sdcard/vbmeta_stock.img
adb shell dd if=/dev/block/by-name/vbmeta_system of=/sdcard/vbmeta_system_stock.img
adb shell dd if=/dev/block/by-name/vbmeta_vendor of=/sdcard/vbmeta_vendor_stock.img
adb shell dd if=/dev/block/by-name/dtbo of=/sdcard/dtbo_stock.img
adb pull /sdcard/boot.img
```
Kéo cả các file còn lại về máy host, **kiểm tra md5** (`adb shell md5sum` so với `md5sum` ở host) và cất bản sao lưu ở nơi an toàn trước khi thoát DSU.

### 4. Patch bằng Magisk
Thoát DSU (khởi động lại về hệ thống thật), cài Magisk, chép `boot.img` vào máy và chọn **Cài đặt → Chọn và vá một tệp**. Nếu log có "Stock boot image detected" và "Patching ramdisk" thì patch `boot`. Nếu máy không có ramdisk trong `boot`, bật Recovery Mode và patch `recovery.img`.

### 5. Tạo vbmeta tắt xác minh
Flag nằm ở byte offset 120 của header AVB. Đặt thành 3 (tắt verity + verification):
```
cp vbmeta_stock.img vbmeta_disabled.img
printf '\x00\x00\x00\x03' | dd of=vbmeta_disabled.img bs=1 seek=120 conv=notrunc
od -An -tx1 -j120 -N4 vbmeta_disabled.img   # phải ra 00 00 00 03
```

### 6. Flash trong fastbootd
```
adb reboot fastboot
fastboot getvar is-userspace    # yes
fastboot flash vbmeta vbmeta_disabled.img
fastboot flash boot magisk_patched.img
fastboot reboot
```
**Flash `vbmeta` trước, `boot` sau.** Mở Magisk kiểm tra: phải thấy phiên bản và Ramdisk: Có.

## Phương án root khác: FolkPatch (APatch)

Trên cùng máy này, FolkPatch 0.13.9 (chế độ Full, kèm Zygisk Next, Hybrid Mount) cũng chạy được, không cần Magisk và không cần mã nguồn kernel. Nguyên lý giống Magisk: dùng app vá **bản sao** của `boot.img` gốc rồi flash như bước 6 (vbmeta đã tắt xác minh từ bước 5). Cài theo hướng dẫn của app, và:

- Lưu lại **SuperKey**; mất key thì phải vá lại.
- Không cài chồng Magisk và FolkPatch lên cùng `boot`.
- Backup phân vùng `boot` đang chạy trước khi thử: `su -c "dd if=/dev/block/by-name/boot of=/sdcard/boot_backup.img bs=4M && sync"`.
- Cài module từng cái một, vì máy không vào được bootloader bằng phím, bootloop khó cứu.

## Thử TWRP (kết quả: chạy được nhưng không dùng `data`)

Mình build thử TWRP 3.7.0_11 từ device tree `android_device_oppo_soda-twrp` (công của rtyutechstudio / wudilsr-Opensource) bằng GitHub Actions. Kết quả:

- Flash vào phân vùng `recovery` bằng `dd` (hoặc app flash), TWRP lên được, màn hình và cảm ứng hoạt động.
- **Không giải mã được `data`** (FBE): nhập đúng PIN vẫn báo "Password failed". Vì vậy không backup/restore `data` hay flash zip từ bộ nhớ trong.
- Không đụng tới `boot` và `vbmeta` nên Android vẫn khởi động bình thường; thoát bằng giữ nút nguồn nếu treo.
- Phân vùng `recovery` có thể chứa cả fastbootd, nên **luôn giữ bản `recovery.img` gốc** để hoàn nguyên.

Hash để đối chiếu (máy mẫu):

| File | SHA-256 |
|---|---|
| `recovery.img` gốc | `72380fd33d24314ae41bf37e48814ff67d9c5edb259eb93c116ba298dc0291da` |
| TWRP build thử | `838db08fa2f3ad8c865de59b24967ccefe173b88e7ada482e8822f2783aec36a` |

Quy trình an toàn: so hash phân vùng `recovery` hiện tại với bản gốc → flash → kiểm hash lại **trước khi reboot** → `su -c "reboot recovery"`. Hoàn nguyên: flash lại `recovery.img` gốc vào `recovery`. Không bấm Wipe/Format Data.

## Lưu ý

- Không động tới phân vùng `recovery` nếu bạn không có bản gốc để hoàn nguyên, vì fastbootd có thể nằm trong đó và là đường vào duy nhất.
- Giữ `boot.img` và `vbmeta_stock.img` gốc để khôi phục. Nếu bootloop mà không vào được fastbootd bằng phím thì khó cứu.
- Không flash ảnh của máy khác hoặc của chip khác.
- Nhận OTA sẽ mất root, patch lại `boot.img` của bản mới.
- Không cần factory reset vì bootloader đã mở sẵn; chỉ cài GSI vĩnh viễn mới phải `fastboot -w`.

## Bản dump

Các phân vùng đã dump (nén xz, kèm `SHA256SUMS.txt`) nếu đã đăng thì nằm ở mục **Releases** của repo. Mỗi máy khác nhau, đừng flash ảnh của máy người khác.
