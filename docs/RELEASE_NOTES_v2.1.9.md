# ZimiBrowser 2.1.9 — bản phát hành cập nhật theo upstream

Ngày phát hành: 2026-12-19

Đây là bản cập nhật của fork ZimiBrowser theo ShardBrowser Launcher **v2.1.7 → v2.1.9**. Giữ nguyên toàn bộ tùy biến của ZimiBrowser: tiếng Việt mặc định, logo, offline engine/fingerprint, không tự cập nhật CDN, đã tắt popup dùng thử ShardX.

Trang phát hành: <https://github.com/caophongofficial/ZimiBrowser/releases/tag/v2.1.9-zimi>

## Tải xuống

| File | Loại | Dung lượng |
|---|---|---:|
| `ZimiBrowser-2.1.9-x64-setup.exe` | Bộ cài NSIS, khuyến nghị cho máy cá nhân | 218.5 MB |
| `ZimiBrowser-2.1.9-x64.msi` | Bộ cài Windows Installer | 224.8 MB |
| `ZimiBrowser-portable-win-x64.exe` | Chạy trực tiếp, không cài đặt | 268.7 MB |

Bản portable cần WebView2 có sẵn trên Windows 10/11. Dữ liệu của mọi bản nằm ở `%APPDATA%\zimibrowser`.

## SHA-256

```text
ZimiBrowser-2.1.9-x64-setup.exe
280D5934209A53956351A8F0DA11B7398D34CA515066B6F2292B92265FA8B4BF

ZimiBrowser-2.1.9-x64.msi
0F6F745C482B01E2E08DD3F9CA65AF63F1E83D00765A8251BE8411CBB0A7CA12

ZimiBrowser-portable-win-x64.exe
D2147577ED487A43C7B9B762B25E504F5AA1894631BF3E45E4A16EA945FA5474
```

## Có gì mới trong bản này

### Nâng engine Chrome 159

- Engine Chromium nâng từ `158.0.8127.36` lên **`159.0.8154.58`** (Windows/macOS `159.0.8154.59`).
- Bộ 220 dấu vân tay mới (manifest `engine_build: 1`, `grease_brand` mới).
- Sửa nhiều lỗi dấu vân tay: múi giờ sau khi máy ngủ, dung lượng site thấy, WebRTC địa chỉ nội bộ, phiên bản macOS, giọng đọc, font noise Windows, WebGPU, built-in AI, màn 120Hz, taskbar Windows, menu bar macOS 26.

### Tự động hoá

- **Chạy theo lịch**: project automation có thể hẹn giờ (một lần / lặp khoảng / theo ngày-tuần).
- **Tab trong automation**: mở, chuyển, chờ, đóng tab trình duyệt.
- Sửa vòng lặp lỗi nhanh làm nóng CPU, sửa Undo trong project editor.

### Mạng & Proxy

- **UDP qua HTTP proxy**: HTTP/3, WebRTC, WebTransport chạy được qua proxy HTTP có UDP.
- **Proxy TLS**: mã hoá kết nối tới HTTP proxy nếu proxy hỗ trợ TLS.
- Sửa DNS bị lọt ngoài proxy, HTTP/3 khi tải nặng, UDP với proxy IPv6-only.
- Kiểm tra UDP tìm thấy UDP trên nhiều proxy hơn.

### Dấu vân tay (rò rỉ đã chặn)

- Tên camera/microphone thật của máy, keyboard layout thật.
- Nhiễu Canvas/WebGL làm xám pixel, đọc pixel bị nhiễu.
- Font trên Windows, font list tự tạo, WebGPU subgroups.
- Âm thanh, passkey, độ trễ mạng khác nhau cho profile mới.
- Ngôn ngữ Auto khu vực Mỹ Latinh, cửa sổ lớn hơn màn hình ảo.

### Cài đặt & tiện ích mới

- **Cửa sổ trình duyệt nhẹ hơn** (tiết kiệm 50–100 MB mỗi cửa sổ).
- **Phím tắt Human Type**.
- Shard Helper mặc định tắt khi cài mới.
- Tự cài Google Docs Offline, xuất/nhập cookie profile nhóm.
- Sửa rò rỉ RAM launcher, crash Linux X11, icon profile nhỏ trên taskbar Windows.

### Sửa lỗi Windows của upstream

- v2.1.8 sửa lỗi launcher 2.1.7 tự tắt khi bấm Start profile trên Windows (stack main thread tràn 1 MB): thêm `/STACK:8388608` trong `build.rs` và `Box::pin` future `launch`.

## Giữ nguyên từ ZimiBrowser

- Tiếng Việt mặc định, thứ tự `Tiếng Việt → English → Русский → 中文（简体）`; 101 khoá i18n mới đã dịch sang tiếng Việt.
- Logo và tên ZimiBrowser, thư mục dữ liệu `%APPDATA%\zimibrowser`.
- Offline: engine + 220 dấu vân tay + manifest nhúng trong bộ cài, không gọi CDN khi chạy.
- Updater endpoints rỗng (không tự cập nhật), đã ẩn popup dùng thử ShardX, trang ShardX vẫn dùng bình thường.
- Sửa so sánh phiên bản cho tag có hậu tố; nút tắt thẻ "Vấn đề cần khắc phục" nằm đúng góc trên-phải.

## Kiểm tra chất lượng

- `npm run check`: pass, 129/129 unit test; i18n, contrast, colors sạch.
- `cargo check`: pass.
- `npm run tauri build`: pass, tạo đủ MSI và NSIS.
- Resource offline: 4 phần engine ghép khớp file gốc (199.5 MB); 220 fingerprint nạp đúng.
- Đã cài và chạy thử trên máy: launcher báo `2.1.9`, engine thực tế chạy **Chrome/159.0.8154.58**, mở profile qua Local API thành công.
- Kiểm tra accessibility sau khởi động: không còn dialog dùng thử ShardX, không còn huy hiệu cập nhật giả.
