---
description: Thao tác với GPM Login Local API (quản lý profile/group/proxy/extension, mở/đóng trình duyệt)
argument-hint: "[việc cần làm với GPM Login]"
---

Bạn cần thao tác với **GPM Login Local API** để hoàn thành yêu cầu bên dưới.

## Bối cảnh

GPM Login chạy một HTTP server cục bộ để điều khiển bằng code: quản lý Profile,
Group, Proxy, Extension và mở/đóng trình duyệt antidetect.

- **Base URL:** `http://localhost:9495/api/v1` (dùng được `127.0.0.1`).
- **Không cần API key / token** — chỉ phục vụ request từ chính máy đó.
- **Port động:** mặc định `9495`; nếu bị chiếm, GPM Login chọn cổng ngẫu nhiên
  trong `8000–10000` và ghi vào file `http.port` ở thư mục dữ liệu app. Nếu
  `9495` fail, đọc `http.port`.
- GPM Login phải đang chạy.

## Phản hồi chung

```json
{ "success": true, "data": {}, "message": "OK", "sender": "GPMLogin Global v1.0.0" }
```
Luôn kiểm tra `success` trước khi dùng `data`; nếu `false` đọc `message`.
Endpoint danh sách trả `data` phân trang (`current_page`, `per_page`, `total`,
`last_page`, `data`); query chung: `page`(1), `page_size`(30), `search`,
`sort`(0=mới→cũ,1=cũ→mới,2=A→Z,3=Z→A). Enum nhận cả số lẫn tên chuỗi.

## Endpoint

### Profiles
- `GET  /profiles` — danh sách (không kèm fingerprint)
- `GET  /profiles/{id}` — chi tiết (kèm fingerprint)
- `POST /profiles/create` — tạo; chỉ `name` bắt buộc, field khác null = mặc định
- `POST /profiles/update/{id}` — cập nhật; field null = giữ nguyên
- `GET  /profiles/delete/{id}?mode=soft|hard` — xoá (soft=thùng rác, hard=vĩnh viễn)
- `GET  /profiles/start/{id}` — mở trình duyệt
- `GET  /profiles/stop/{id}` — đóng trình duyệt
- `GET  /browsers/versions` — phiên bản Chromium/Firefox

Field body profile chính: `name`, `group_id`, `raw_proxy`
(`ip:port` | `ip:port:user:pass` | `scheme://...`), `browser_type`
(1=chrome,2=firefox,3=edge,4=opera,5=brave), `browser_version`, `os_type`
(1=Windows,2=macOS Intel,3=macOS ARM,4=Linux,5=Android), `custom_user_agent`,
`webrtc_mode` (1=theo IP,2=cố định,3=thật,4=tắt), `canvas_mode`
(1=nhiễu,2=thật,3=chặn), `webgl_image_mode`, `webgl_metadata_mode`,
`audio_mode`, `font_mode`, `geolocation_mode`, `timezone_base_on_ip`,
`timezone`, `is_language_base_on_ip`, `fixed_language`, `startup_urls`, `note`.

Query `start`: `remote_debugging_port`, `window_scale`, `window_pos`,
`window_size`, `skip_proxy_check`, `addition_args`. Response `start` trả
`remote_debugging_port` + `websocket_debugging_url`:
- Playwright → `chromium.connectOverCDP(websocket_debugging_url)` (Node) hoặc
  `p.chromium.connect_over_cdp(ws_url)` (Python); dùng context/page sẵn có
  (`browser.contexts()[0]`), **không** `chromium.launch()`. `browser.close()`
  chỉ ngắt CDP — đóng hẳn bằng `GET /profiles/stop/{id}`.
- Puppeteer → `puppeteer.connect({ browserWSEndpoint: websocket_debugging_url })`.
- Selenium → `debuggerAddress = 127.0.0.1:{remote_debugging_port}`.

### Groups
- `GET /groups`, `GET /groups/{id}`
- `POST /groups/create` — body `name` (bắt buộc), `sort_order`
- `POST /groups/update/{id}` — `name`, `sort_order` (chỉ áp dụng khi >0)
- `GET /groups/delete/{id}`

### Proxies
- `GET /proxies`, `GET /proxies/{id}`
- `POST /proxies/create` — body `raw_proxy` (bắt buộc)
- `POST /proxies/update/{id}` — `raw_proxy`
- `GET /proxies/delete/{id}`

### Extensions
- `GET /extensions` — mảng (không phân trang)
- `GET /extensions/update-state/{id}?active=true|false&applied_group_ids=id1,id2`

## Workflow tạo & chạy profile
1. (Tuỳ chọn) `GET /browsers/versions`.
2. `POST /profiles/create` `{ "name": "..." }` → lấy `data.id`.
3. `GET /profiles/start/{id}` → dùng `websocket_debugging_url` / `remote_debugging_port`.
4. `GET /profiles/stop/{id}` khi xong.

Lưu ý: xoá `hard` không khôi phục được — xác nhận với người dùng trước.

## Yêu cầu người dùng

$ARGUMENTS
