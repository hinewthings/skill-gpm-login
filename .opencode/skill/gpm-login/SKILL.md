---
name: gpm-login
description: >-
  Thao tác với GPM Login Local API (HTTP server chạy cục bộ tại localhost:9495)
  để quản lý Profile, Group, Proxy, Extension và mở/đóng trình duyệt antidetect
  qua code. Dùng khi người dùng muốn tạo/chạy/dừng/xoá profile, gán proxy, quản
  lý group/extension, hoặc điều khiển trình duyệt GPM Login bằng
  Selenium/Puppeteer/Playwright.
---

# GPM Login Local API

GPM Login chạy một **HTTP server cục bộ** để điều khiển phần mềm bằng code:
tạo/chạy/dừng profile, quản lý group, proxy, extension và tự động hoá trình duyệt.

## Nguyên tắc quan trọng

- **Base URL:** `http://localhost:9495/api/v1` (cũng dùng được `127.0.0.1`).
- **Không cần API key / token** — server chỉ phục vụ request từ chính máy đó.
- **Port động:** mặc định `9495`. Nếu cổng bị chiếm, GPM Login tự chọn cổng ngẫu
  nhiên trong khoảng `8000–10000` và ghi cổng thực vào file `http.port` trong thư
  mục dữ liệu cục bộ của app. Nếu request tới `9495` fail, đọc `http.port`.
- **GPM Login phải đang chạy** trên máy thì API mới hoạt động.

## Cấu trúc phản hồi chung

```json
{ "success": true, "data": {}, "message": "OK", "sender": "GPMLogin Global v1.0.0" }
```
Luôn kiểm tra `success` trước khi đọc `data`; nếu `false`, đọc `message`.

## Phân trang

Endpoint danh sách trả `data` là object phân trang (`current_page`, `per_page`,
`total`, `last_page`, `data`). Query chung: `page` (1), `page_size` (30),
`search`, `sort`. `sort`: `0`=mới→cũ, `1`=cũ→mới, `2`=A→Z, `3`=Z→A.

## Enum

Trường enum chấp nhận cả số lẫn tên chuỗi: `"browser_type": 1` ≡ `"chrome"`.

---

## Endpoint tra cứu nhanh

### Profiles
| Method | Path | Mô tả |
|--------|------|-------|
| GET  | `/profiles` | Danh sách (không kèm fingerprint) |
| GET  | `/profiles/{id}` | Chi tiết (kèm fingerprint) |
| POST | `/profiles/create` | Tạo (chỉ `name` bắt buộc) |
| POST | `/profiles/update/{id}` | Cập nhật (null = giữ nguyên) |
| GET  | `/profiles/delete/{id}?mode=soft\|hard` | Xoá |
| GET  | `/profiles/start/{id}` | Mở → trả port + websocket URL |
| GET  | `/profiles/stop/{id}` | Đóng trình duyệt |
| GET  | `/browsers/versions` | Phiên bản Chromium/Firefox |

### Groups
| GET `/groups` | GET `/groups/{id}` | POST `/groups/create` | POST `/groups/update/{id}` | GET `/groups/delete/{id}` |

### Proxies
| GET `/proxies` | GET `/proxies/{id}` | POST `/proxies/create` | POST `/proxies/update/{id}` | GET `/proxies/delete/{id}` |

### Extensions
| GET `/extensions` | GET `/extensions/update-state/{id}?active=true\|false&applied_group_ids=id1,id2` |

---

## Workflow tạo & chạy profile

1. (Tuỳ chọn) `GET /browsers/versions` để lấy `browser_version`.
2. `POST /profiles/create` `{ "name": "..." }` → lấy `data.id`.
3. `GET /profiles/start/{id}` → `remote_debugging_port`, `websocket_debugging_url`.
4. Puppeteer/Playwright connect qua `websocket_debugging_url`; Selenium dùng
   `debuggerAddress = 127.0.0.1:{remote_debugging_port}`.
5. `GET /profiles/stop/{id}` khi xong.

Xoá `hard` không khôi phục được — xác nhận với người dùng trước.

## Điều khiển bằng Playwright (CDP)

Sau khi `start`, connect qua `websocket_debugging_url` bằng
`connectOverCDP` / `connect_over_cdp` (GPM Login chạy nền Chromium). **Không**
dùng `chromium.launch()`.

```js
const { chromium } = require('playwright');
const browser = await chromium.connectOverCDP(res.data.websocket_debugging_url);
const context = browser.contexts()[0];               // context sẵn có của profile
const page = context.pages()[0] || await context.newPage();
await page.goto('https://google.com');
await browser.close();                                // chỉ ngắt CDP, không tắt trình duyệt
```

```python
with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp(ws_url)
    context = browser.contexts[0]
    page = context.pages[0] if context.pages else context.new_page()
    page.goto("https://google.com")
    browser.close()
```

Dùng context/page sẵn có của profile; `browser.close()` chỉ ngắt CDP — đóng hẳn
bằng `GET /profiles/stop/{id}`.

Chi tiết body/query đầy đủ (kể cả snippet Playwright/Selenium/Puppeteer đầy đủ và
field fingerprint) xem `reference.md`.
