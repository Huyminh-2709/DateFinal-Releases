<p align="center">
  <img src="icon/datewecher-final-icon.png" alt="DateWecher Final Icon" width="112" />
</p>

<h1 align="center">DateWecher Final</h1>
<p align="center">
  <strong>Lịch Âm Dương · Thời tiết 7 ngày · Đồng hồ &amp; Tiện ích Màn hình chính cho Android và Windows 10/11</strong>
</p>

---

> [!IMPORTANT]
> ## 📢 Thông báo chính thức đổi tên ứng dụng: DateFinal → DateWecher Final
>
> Kể từ phiên bản **3.0.1**, ứng dụng **DateFinal** *(từng thử nghiệm tên FirstJecTheme ở bản 3.0.0)* chính thức đổi tên thành **DateWecher Final**, đồng bộ toàn diện tên gọi và biểu tượng mới trên **Android**, **Windows 10/11** và **GitHub Releases**.
>
> **Official Rename Notice:** Effective version **3.0.1**, **DateFinal** *(briefly FirstJecTheme in 3.0.0)* is officially renamed to **DateWecher Final**.
>
> **Cập nhật tự động (OTA) vẫn giữ nguyên dữ liệu:** Địa chỉ kho phát hành (Huyminh-2709/DateFinal-Releases), mã gói Android (com.lichvannang.lockscreen), khóa ký và thư mục cấu hình Windows (%LOCALAPPDATA%\DateFinal) được giữ nguyên hoàn toàn — người dùng bản **DateFinal** hoặc **FirstJecTheme** cũ vẫn tự động nhận bản cập nhật **DateWecher Final 3.0.1** mà không mất ghi chú hay cài đặt.

---

## ✨ Có gì mới ở DateWecher Final 3.0.1 (ersionCode = 24)

- **Đổi tên & Biểu tượng mới đồng bộ**: Cập nhật tên **DateWecher Final** và biểu tượng đồng hồ trăng khuyết bầu trời đêm (.ico đa kích thước 16..256 px làm nét trên Windows, Adaptive Icon trên Android).
- **Thêm nhiều phông chữ & Nhập Font tùy ý (.ttf / .otf / .ttc)**: Bổ sung *Times New Roman*, *Arial*, *Georgia*, *Calibri / Condensed*, *Consolas / Light Sans* và nút nhập phông chữ tùy chọn cho cả **Đồng hồ** và **Chữ ký**.
- **Giao diện thích ứng Sáng / Tối & Chủ đề mới**:
  - **Android**: Tự động thích ứng **Sáng / Tối theo hệ thống** (System / Light / Dark), **5 tông màu giao diện app**, **4 bộ màu chủ đề mới** (*Cosmic*, *Sunset*, *Sakura*, *Obsidian*) và **2 bố cục mới** (*Aurora*, *Magazine*).
  - **Windows 10/11**: Thêm 5 tông màu Control Center, 2 bố cục nhanh (*Tối giản giữa*, *Dải ngang dưới*) và 4 bộ màu kính mới.
- **Nâng cấp Đồng hồ kim**: Thêm 4 kiểu mặt đồng hồ kim (**Chrono**, **Số La Mã**, **Mặt Trăng**, **Lộ Cơ** — tổng 8 kiểu), chỉnh **kích thước mặt đồng hồ kim** trên Android (80..240 dp Màn khóa, 64..180 dp Widget), bật/tắt số mặt đồng hồ, chỉnh độ dày và màu kim riêng.
- **Tối ưu RAM tối đa**:
  - **Windows 10/11**: Nhân **C99 (datefinal_fx.dll)** biên dịch bằng Zig 0.17.1 phủ đủ 7 hiệu ứng với mảng cấu trúc cố định (0 cấp phát heap mỗi khung hình) + giới hạn QPixmapCache.
  - **Android**: Bộ thu hồi bộ nhớ tự động MemoryOptimizer (ComponentCallbacks2) + giới hạn LruCache phông chữ & bitmap tiết kiệm RAM.

## 📦 Tải về phiên bản mới nhất (3.0.1)

- **Android (APK):** [DateWecherFinal-3.0.1.apk](https://github.com/Huyminh-2709/DateFinal-Releases/releases/latest/download/DateWecherFinal-3.0.1.apk) *(từ Android 10 / API 29 trở lên)*
- **Windows 10 / 11 (EXE):** [DateWecherFinal-Win11-3.0.1.exe](https://github.com/Huyminh-2709/DateFinal-Releases/releases/latest/download/DateWecherFinal-Win11-3.0.1.exe)
- **Tất cả bản phát hành:** [GitHub Releases](https://github.com/Huyminh-2709/DateFinal-Releases/releases)