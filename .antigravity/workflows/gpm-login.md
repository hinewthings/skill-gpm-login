---
description: Thao tác với GPM Login Local API (quản lý profile/group/proxy/extension, mở/đóng trình duyệt antidetect)
---

# Workflow: GPM Login Local API

Dùng workflow này khi cần thao tác với **GPM Login Local API** — quản lý Profile,
Group, Proxy, Extension và mở/đóng trình duyệt antidetect qua code.

## Nguyên tắc

- **Base URL:** `http://localhost:9495/api/v1` (dùng được `127.0.0.1`).
- **Không cần API key / token** — server chỉ phục vụ request từ chính máy đó.
- **Port động:** mặc định `9495`; nếu bị chiếm, GPM Login chọn cổng ngẫu nhiên
  trong `8000–10000` và ghi cổng thực vào file `http.port` ở thư mục dữ liệu app.
  Nếu request `9495` fail, đọc `http.port` để lấy cổng đúng.
- GPM Login phải đang chạy trên máy.
- Mọi phản hồi là JSON: `{ "success", "data", "message", "sender" }`. Luôn kiểm
  tra `success` trước khi dùng `data`; nếu `false`, đọc `message`.

## Quy ước chung

- Endpoint danh sách trả `data` phân trang (`current_page`, `per_page`, `total`,
  `last_page`, `data`). Query chung: `page`(1), `page_size`(30), `search`,
  `sort` (`0`=mới→cũ, `1`=cũ→mới, `2`=A→Z, `3`=Z→A).
- Trường enum nhận cả số lẫn tên chuỗi (`"browser_type": 1` ≡ `"chrome"`).

## Endpoint

### Profiles
- `GET  /profiles` — danh sách (không kèm fingerprint)
- `GET  /profiles/{id}` — chi tiết (kèm fingerprint)
- `POST /profiles/create` — tạo; chỉ `name` bắt buộc, field khác null = mặc định
- `POST /profiles/update/{id}` — cập nhật; field null = giữ nguyên
- `GET  /profiles/delete/{id}?mode=soft|hard` — xoá (soft=thùng rác, hard=vĩnh viễn)
- `GET  /profiles/start/{id}` — mở trình duyệt → trả `remote_debugging_port` + `websocket_debugging_url`
- `GET  /profiles/stop/{id}` — đóng trình duyệt
- `GET  /browsers/versions` — phiên bản Chromium/Firefox

Field body profile chính: `name`, `group_id`, `raw_proxy`
(`ip:port` | `ip:port:user:pass` | `scheme://...`), `browser_type`
(1=chrome,2=firefox,3=edge,4=opera,5=brave), `browser_version`, `os_type`
(1=Windows,2=macOS Intel,3=macOS ARM,4=Linux,5=Android), `custom_user_agent`,
`webrtc_mode` (1=theo IP,2=cố định,3=thật,4=tắt), `canvas_mode`
(1=nhiễu,2=thật,3=chặn), `webgl_image_mode`, `webgl_metadata_mode`, `audio_mode`,
`font_mode`, `geolocation_mode`, `timezone_base_on_ip`, `timezone`,
`is_language_base_on_ip`, `fixed_language`, `startup_urls`, `note`.

Query `start`: `remote_debugging_port`, `window_scale`, `window_pos`,
`window_size`, `skip_proxy_check`, `addition_args`.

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

## Các bước — tạo & chạy profile

1. (Tuỳ chọn) `GET /browsers/versions` để lấy `browser_version`.
2. `POST /profiles/create` với `{ "name": "..." }` → lấy `data.id`.
3. `GET /profiles/start/{id}` → nhận `remote_debugging_port` và
   `websocket_debugging_url`.
4. Điều khiển trình duyệt:
   - Playwright → `chromium.connectOverCDP(websocket_debugging_url)` (Node) /
     `p.chromium.connect_over_cdp(ws_url)` (Python).
   - Puppeteer → `puppeteer.connect({ browserWSEndpoint: websocket_debugging_url })`.
   - Selenium → `debuggerAddress = 127.0.0.1:{remote_debugging_port}`.
5. `GET /profiles/stop/{id}` khi hoàn tất.

## Điều khiển bằng Playwright (CDP)

GPM Login chạy nền Chromium; luôn **attach** qua CDP, không `launch()`.

```js
// Node.js
const { chromium } = require('playwright');
const browser = await chromium.connectOverCDP(res.data.websocket_debugging_url);
const context = browser.contexts()[0];              // context sẵn có của profile
const page = context.pages()[0] || await context.newPage();
await page.goto('https://google.com');
await browser.close();                               // chỉ ngắt CDP, không tắt trình duyệt
```

```python
# Python
with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp(ws_url)
    context = browser.contexts[0]
    page = context.pages[0] if context.pages else context.new_page()
    page.goto("https://google.com")
    browser.close()
```

- Dùng context/page sẵn có để giữ nguyên fingerprint/proxy/cookie.
- `browser.close()` chỉ ngắt CDP — muốn đóng hẳn gọi `GET /profiles/stop/{id}`.

## Cảnh báo

- Xoá `hard` là **không thể khôi phục** (xoá cả dữ liệu trên đĩa) — xác nhận với
  người dùng trước khi thực hiện.
- `start` với profile đã mở sẵn → trả kết quả cache (không mở lại).
