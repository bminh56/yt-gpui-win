# YT GPUI Downloader (Windows)

Ứng dụng tải video và âm thanh YouTube cho Windows, viết bằng **Rust + GPUI**, ưu tiên gọn nhẹ dạng **portable** và cấu hình tập trung trong 1 file `config.json`.

## Tính năng chính

- **Định dạng hỗ trợ:** `MP4`, `MP3`
- **Loại nội dung:**
  - `Video + Audio` (tự động gộp bằng FFmpeg)
  - `Video` (chỉ hình)
  - `Audio` (chỉ tiếng)
- **Chất lượng video:** `144p`, `240p`, `360p`, `480p (SD)`, `720p (HD)`, `1080p (Full HD)`, `1440p (2K)`, `2160p (4K)`
- **2 giao diện (Theme):**
  - **Liquid Glass:** Bo góc mềm, nền kính bán trong suốt
  - **Android:** Phong cách Material gọn gàng, tương phản rõ
- **Lấy thông tin & xem trước:**
  - Dán link YouTube, bấm **Lấy thông tin** để xem tiêu đề, kênh, thời lượng trước khi tải
  - Xem trước video/audio vừa tải xong bằng `ffplay`
- **Trang Giới thiệu:** Hiển thị phiên bản hiện tại, công cụ sử dụng và thông tin repo
- **Cấu hình 1 file JSON:** Tự động lưu thư mục tải về, giao diện, chất lượng mặc định, repo cập nhật vào `config.json`
- **Tự cập nhật từ GitHub Releases:** Kiểm tra bản mới, chỉ tải và cài đặt sau khi người dùng xác nhận

## Cấu trúc thư mục chạy (Portable)

Đặt các file công cụ vào thư mục `tools/` nằm cạnh file `.exe`:

```text
yt-gpui-win/
├── yt-gpui-win.exe
├── config.json          # Tự tạo khi chạy lần đầu
└── tools/
    ├── yt-dlp.exe
    ├── ffmpeg.exe
    ├── ffprobe.exe
    └── ffplay.exe
