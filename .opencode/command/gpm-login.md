---
description: Thao tác với GPM Login Local API (quản lý profile/group/proxy/extension, mở/đóng trình duyệt)
---

Sử dụng skill `gpm-login` để thao tác với GPM Login Local API.

Đọc file skill `.opencode/skill/gpm-login/SKILL.md` (và `reference.md` khi cần
chi tiết tham số) trước khi gọi API.

Tóm tắt:
- Base URL: `http://localhost:9495/api/v1` (không cần token). Nếu fail, đọc port
  thực trong file `http.port` ở thư mục dữ liệu GPM Login.
- Luôn kiểm tra `success` trong phản hồi JSON trước khi dùng `data`.
- Tạo profile: `POST /profiles/create` (chỉ `name` bắt buộc).
- Mở profile: `GET /profiles/start/{id}` → dùng `websocket_debugging_url`
  (Puppeteer/Playwright) hoặc `remote_debugging_port` (Selenium).
- Đóng: `GET /profiles/stop/{id}`.

Yêu cầu của người dùng: $ARGUMENTS
