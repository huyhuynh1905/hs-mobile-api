# HSMobileAPI

**Ứng dụng macOS để kiểm thử và gỡ lỗi API trên thiết bị di động.**

HSMobileAPI giúp lập trình viên và QA theo dõi request và response từ Android, iPhone và simulator. Bạn có thể xem dữ liệu API, gửi lại request, trả phản hồi mẫu hoặc mô phỏng độ trễ để kiểm tra cách ứng dụng xử lý từng tình huống.

## Tính năng

- **Theo dõi HTTP(S) và WebSocket** — Xem URL, mã trạng thái, header, body và các frame WebSocket. Lọc request theo method, host hoặc path.
- **Mock và chuyển đích API** — Dùng **Map Local** để trả phản hồi mẫu hoặc **Map Remote** để chuyển request sang URL khác.
- **Chỉnh sửa và gửi lại request** — Dùng **Edit & Replay** để thay đổi method, URL, header hoặc body rồi gửi lại.
- **Breakpoint và độ trễ** — Tạm dừng để kiểm tra hoặc chỉnh sửa request và response. Thêm độ trễ để thử trạng thái tải và timeout.
- **Lưu phiên kiểm thử** — Ghi API vào danh sách có tên, lưu các request đã chọn vào thư mục hoặc xuất phiên debug để mở lại.
- **Không tracking** — Bỏ qua những endpoint không cần theo dõi. Xóa endpoint khỏi tab **Không tracking** để ghi nhận lại.
- **Preset QA** — Gom quy tắc theo từng kịch bản, bật hoặc tắt cả nhóm và chia sẻ qua tệp JSON.

## Tải xuống và cài đặt

| Phiên bản | Hệ điều hành | Tải xuống |
| --- | --- | --- |
| HSMobileAPI v1.0.1 | macOS 14 Sonoma trở lên | [Tải HSMobileAPI_v101.dmg](https://github.com/huyhuynh1905/hs-mobile-api/releases/download/v1.0.1/HSMobileAPI_v101.dmg) |

[Xem ghi chú phát hành v1.0.1](https://github.com/huyhuynh1905/hs-mobile-api/releases/tag/v1.0.1)

1. Tải và mở tệp `HSMobileAPI_v101.dmg`.
2. Kéo **HSMobileAPI** vào thư mục **Applications**.
3. Mở **HSMobileAPI** từ **Applications**.
4. Nếu máy chưa có `mitmdump`, cài [mitmproxy](https://docs.mitmproxy.org/stable/overview/installation/). Trong HSMobileAPI, mở **Setup** và chọn đường dẫn đến `mitmdump` để chạy proxy.


## Bắt đầu sử dụng

1. Chọn chế độ phù hợp với thiết bị hoặc simulator cần kiểm thử.
2. Mở **Check** để xem các bước thiết lập kết nối còn thiếu.
3. Bấm **Start Proxy** và chờ trạng thái **Running**.
4. Gọi API từ ứng dụng đang kiểm thử rồi mở **Traffic** để xem kết quả.
5. Bấm chuột phải vào một request để tạo rule, mở **Edit & Replay** hoặc chọn **Không tracking API này**.

Để đọc nội dung HTTPS, thiết bị hoặc ứng dụng kiểm thử cần tin cậy chứng chỉ CA của proxy.

## Yêu cầu hệ thống

- macOS 14 Sonoma trở lên.
- `mitmdump` để chạy proxy.
- ADB khi dùng kết nối Android qua USB hoặc cần phát hiện Android Emulator.

## Bản phát hành

Mục **Releases** chứa các tệp `.dmg` và ghi chú cập nhật của HSMobileAPI. Mã nguồn được quản lý riêng.

---

Phát triển bởi **Helvior Solutions**.
