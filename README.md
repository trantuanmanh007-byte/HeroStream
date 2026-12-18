# HeroStream Android Wrapper

Dự án đóng gói `herostream.html` thành ứng dụng Android APK độc lập.

## Tính năng đã cấu hình sẵn
- Chạy qua `WebViewAssetLoader` (`https://appassets.androidplatform.net/...`) giúp lưu `localStorage`, nạp HLS.js và gọi API ổn định.
- Hỗ trợ phát toàn màn hình xoay ngang (`onShowCustomView`) và ẩn thanh điều hướng.
- Hỗ trợ chọn file video, phụ đề `.srt`/`.vtt`, danh sách M3U/JSON từ bộ nhớ máy (`onShowFileChooser`).
- Cho phép phát cả luồng `http://` lẫn `https://` (`usesCleartextTraffic="true"`).
- Giữ sáng màn hình khi đang xem phim và không tải lại video khi xoay màn hình.

## Cách build ra file .apk (không cần cài Android Studio)
1. Giải nén thư mục này.
2. Tải file `herostream.html` từ khung Preview và ghi đè vào `app/src/main/assets/herostream.html`.
3. Tạo một repository mới trên GitHub và đẩy toàn bộ thư mục lên nhánh `main`.
4. Vào tab **Actions** trên GitHub -> chọn lượt chạy **Build HeroStream APK** -> tải tệp `HeroStream-APK` chứa `app-debug.apk` về cài lên máy Android.
