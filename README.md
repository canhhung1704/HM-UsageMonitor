# HM-UsageMonitor

Plugin theo dõi mức sử dụng token (input mới, cache, output), độ đầy context và hạn mức usage còn lại (giới hạn 5 giờ và giới hạn tuần) cho Google Antigravity.

## 1. Yêu cầu trước khi cài

- Đã cài **Google Antigravity** (bản Desktop hoặc IDE).
- Đã cài **Node.js** từ phiên bản 18 trở lên (kiểm tra bằng lệnh `node -v` trong Terminal/PowerShell).

## 2. Cách cài đặt

### Bước 1 — Đưa thư mục plugin vào đúng vị trí

- Giải nén gói plugin để có thư mục `HM-UsageMonitor` (bên trong chứa trực tiếp `plugin.json`, `server.mjs`, `mcp_config.json`, `ui/index.html`...).
- Chép thư mục `HM-UsageMonitor` vào thư mục plugin toàn cục của Antigravity:
  - **Windows**: `%USERPROFILE%\.gemini\config\plugins\HM-UsageMonitor` (tức `C:\Users\<TênUser>\.gemini\config\plugins\HM-UsageMonitor`)
  - **macOS / Linux**: `~/.gemini/config/plugins/HM-UsageMonitor`
- *(Nếu cài từ GitHub bằng CLI)*:
  ```bash
  agy plugin install https://github.com/canhhung1704/HM-UsageMonitor
  ```

### Bước 2 — Cài thư viện chạy server

*(Bỏ qua bước này nếu bản gửi kèm đã có sẵn thư mục `node_modules`)*

Mở Terminal / PowerShell tại thư mục `HM-UsageMonitor` và chạy:

```bash
npm install --omit=dev
```

*(Chỉ cần chạy `npm install` và `npm run build` nếu bạn tự chỉnh sửa mã nguồn giao diện trong `ui-src/` hoặc `build-ui.mjs`.)*

### Bước 3 — Bật plugin trong Antigravity

- Đóng và mở lại Antigravity.
- Vào mục **Skills & Customizations** (hoặc **Plugins**) ở thanh bên trái, kiểm tra **HM-UsageMonitor** đang ở trạng thái bật.

## 3. Cách mở bảng theo dõi

- **Thanh bên trái**: bấm trực tiếp mục **HM-UsageMonitor** để xem toàn màn hình.
- **Khung phụ bên phải (Side Pane)**: bấm dấu `+` trên thanh tab khung phụ rồi chọn **HM-UsageMonitor** để vừa làm việc vừa theo dõi.
- **Trong khung chat**: nhắn trực tiếp *"Mở bảng theo dõi HM-UsageMonitor"*.

## 4. Hướng dẫn các mục trên giao diện

- **Thanh điều khiển trên cùng**:
  - Bật/tắt **Tự cập nhật (5s)** hoặc bấm **Làm mới** thủ công.
  - Hộp chọn ngay bên dưới dùng để chuyển nhanh giữa các phiên hội thoại.
- **Tab Phiên hiện tại**:
  - **Usage còn lại (model đang dùng)**: hiển thị **Giới hạn 5 giờ** và **Giới hạn tuần** kèm thời gian làm mới của đúng nhóm model đang dùng.
  - **Độ đầy Context (lượt gần nhất)**: lượng token ngữ cảnh hiện tại so với giới hạn của model; khi vượt 70% sẽ hiện nhắc dùng lệnh `/compact` để nén ngữ cảnh.
  - **Tổng quan phiên và biểu đồ**: tổng token, tỷ lệ dùng Cache, Output token, số lượt gọi model/công cụ và biểu đồ tăng trưởng Context 60 lượt gần nhất.
- **Tab Usage còn lại**: xem nhanh toàn bộ các nhóm model (ví dụ **Gemini Models**, **Claude and GPT models**) gồm giới hạn tuần, giới hạn 5 giờ, thời gian làm mới và vòng tròn tiến độ.
- **Tab Theo ngày**: thống kê tổng số phiên, lượt gọi và lượng token theo từng ngày (30 ngày gần nhất).
- **Tab Theo model**: thống kê tỷ trọng và chi tiết Input mới, Cache, Output theo từng model.
- **Tab Tất cả phiên**: danh sách 50 phiên gần nhất, bấm vào từng phiên để xem chi tiết.

## 5. Xử lý lỗi thường gặp

- **Không thấy plugin trong Antigravity**: kiểm tra xem thư mục có bị lồng 2 lớp (`HM-UsageMonitor\HM-UsageMonitor`) không; bên trong `plugins\HM-UsageMonitor` phải thấy trực tiếp file `plugin.json`, sau đó khởi động lại Antigravity.
- **Plugin báo lỗi không tải được dữ liệu**: kiểm tra đã cài Node.js (`node -v`) và đã chạy `npm install --omit=dev` trong thư mục `HM-UsageMonitor`.
- **Mục Usage còn lại báo "Chưa kết nối"**: đảm bảo Antigravity đang chạy và đã đăng nhập tài khoản, rồi bấm **Làm mới**.
- **Chưa có thống kê token**: gửi ít nhất một tin nhắn trong Antigravity rồi bấm **Làm mới**.
