# Root máy "CPH2127" (Snapdragon bengal, ColorOS 11.1) khi không có firmware gốc

Hướng dẫn root một máy mang tên OPPO CPH2127 (chip Snapdragon, tên mã `bengal`, ColorOS 11.1 / Android 11) mà **không tìm được firmware gốc**, không vào được bootloader/recovery bằng phím, chỉ vào được **fastbootd** bằng `adb reboot fastboot`. Bootloader của máy đã được mở sẵn.

> Máy thử nghiệm là hàng chỉnh sửa (hiển thị 8/256 GB nhưng phần cứng thật 4/128 GB). Các bước dưới đây áp dụng được cho các máy tương tự, nhưng **mỗi máy khác nhau**. Tự chịu rủi ro, có thể hỏng máy.

## Ý tưởng chính

Không có `boot.img` gốc để patch, nên ta **lấy nó trực tiếp từ máy** bằng cách chạy một GSI qua DSU (DSU vẫn dùng `boot` thật của máy, và GSI userdebug cho `adb root`), `dd` các phân vùng ra rồi patch bằng Magisk.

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

## Lưu ý

- Không động tới phân vùng `recovery` nếu fastbootd nằm trong đó, vì đó có thể là đường vào duy nhất.
- Giữ `boot.img` và `vbmeta_stock.img` gốc để khôi phục. Nếu bootloop mà không vào được fastbootd bằng phím thì khó cứu.
- Không flash ảnh của máy khác hoặc của chip khác.
- Nhận OTA sẽ mất root, patch lại `boot.img` của bản mới.
- Không cần factory reset vì bootloader đã mở sẵn; chỉ cài GSI vĩnh viễn mới phải `fastboot -w`.
