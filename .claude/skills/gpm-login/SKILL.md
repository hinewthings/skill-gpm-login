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
  mục dữ liệu cục bộ của app. Nếu request tới `9495` fail, hãy đọc `http.port` để
  lấy cổng đúng.
- **GPM Login phải đang chạy** trên máy thì API mới hoạt động.

## Cấu trúc phản hồi chung

Mọi phản hồi là JSON theo khuôn dạng:

```json
{
  "success": true,
  "data": {},
  "message": "OK",
  "sender": "GPMLogin Global v1.0.0"
}
```

- `success`: true/false — luôn kiểm tra field này trước khi đọc `data`.
- `data`: payload (object / array / null).
- `message`: `"OK"` hoặc thông báo lỗi.

## Phân trang (endpoint danh sách)

Các endpoint "lấy tất cả" trả về `data` là object phân trang:

```json
{
  "current_page": 1,
  "per_page": 30,
  "total": 120,
  "last_page": 4,
  "data": [ /* danh sách item */ ]
}
```

Query params dùng chung: `page` (mặc định 1), `page_size` (mặc định 30),
`search` (từ khoá), `sort` (số nguyên).

**Giá trị `sort`:** `0` = mới→cũ (mặc định), `1` = cũ→mới, `2` = tên A→Z, `3` = tên Z→A.

## Enum (số hoặc chuỗi)

Các trường enum (`browser_type`, `os_type`, `canvas_mode`…) chấp nhận **cả số
lẫn tên chuỗi** (không phân biệt hoa thường). Ví dụ `"browser_type": 1` ≡
`"browser_type": "chrome"`.

---

## Endpoint tra cứu nhanh

> Chi tiết đầy đủ tham số body/query từng endpoint xem `reference.md`.

### Profiles
| Method | Path | Mô tả |
|--------|------|-------|
| GET  | `/profiles` | Danh sách profile (phân trang, không kèm fingerprint) |
| GET  | `/profiles/{id}` | Chi tiết 1 profile (kèm fingerprint) |
| POST | `/profiles/create` | Tạo profile (chỉ `name` bắt buộc) |
| POST | `/profiles/update/{id}` | Cập nhật một phần (null = giữ nguyên) |
| GET  | `/profiles/delete/{id}?mode=soft\|hard` | Xoá (soft=thùng rác, hard=vĩnh viễn) |
| GET  | `/profiles/start/{id}` | Mở trình duyệt → trả về port + websocket URL |
| GET  | `/profiles/stop/{id}` | Đóng trình duyệt |
| GET  | `/browsers/versions` | Danh sách phiên bản Chromium/Firefox |

### Groups
| Method | Path | Mô tả |
|--------|------|-------|
| GET  | `/groups` | Danh sách group |
| GET  | `/groups/{id}` | Chi tiết 1 group |
| POST | `/groups/create` | Tạo group (`name`, `sort_order`) |
| POST | `/groups/update/{id}` | Cập nhật (`sort_order` chỉ áp dụng khi > 0) |
| GET  | `/groups/delete/{id}` | Xoá group |

### Proxies
| Method | Path | Mô tả |
|--------|------|-------|
| GET  | `/proxies` | Danh sách proxy |
| GET  | `/proxies/{id}` | Chi tiết 1 proxy |
| POST | `/proxies/create` | Tạo proxy (`raw_proxy`) |
| POST | `/proxies/update/{id}` | Cập nhật proxy |
| GET  | `/proxies/delete/{id}` | Xoá proxy |

### Extensions
| Method | Path | Mô tả |
|--------|------|-------|
| GET  | `/extensions` | Danh sách extension (mảng, không phân trang) |
| GET  | `/extensions/update-state/{id}?active=true\|false&applied_group_ids=id1,id2` | Bật/tắt extension |

---

## Workflow điển hình

### Tạo và chạy profile
1. (Tuỳ chọn) `GET /browsers/versions` để lấy `browser_version`.
2. `POST /profiles/create` với `{ "name": "...", ... }` → lấy `data.id`.
3. `GET /profiles/start/{id}` → nhận `remote_debugging_port` và
   `websocket_debugging_url`.
4. Điều khiển trình duyệt:
   - **Puppeteer/Playwright:** connect qua `websocket_debugging_url`.
   - **Selenium:** đặt `debuggerAddress = 127.0.0.1:{remote_debugging_port}`.
5. `GET /profiles/stop/{id}` khi xong.

### Tạo profile tối giản
`name` là field **bắt buộc duy nhất**. Bỏ qua/null mọi field khác → dùng cấu
hình mặc định và fingerprint random tự động.

```json
POST /api/v1/profiles/create
{ "name": "Test profile from api" }
```

## Lưu ý khi tự động hoá

- Luôn kiểm tra `success` trước khi dùng `data`; nếu `false`, đọc `message`.
- `start` với profile đã mở sẵn → trả về kết quả cache (không mở lại).
- Dùng `skip_proxy_check=true` khi start để bỏ qua bước kiểm tra proxy (nhanh hơn).
- Xoá `hard` là **không thể khôi phục** (xoá cả dữ liệu trên đĩa) — xác nhận với
  người dùng trước khi dùng.

## Điều khiển bằng Playwright (CDP)

Sau khi `GET /profiles/start/{id}`, kết nối Playwright qua
`websocket_debugging_url` bằng `connectOverCDP` (GPM Login chạy nền Chromium).
**Không** dùng `chromium.launch()` — trình duyệt đã do GPM Login khởi chạy nên
cần attach để giữ nguyên fingerprint/proxy/cookie.

### Node.js
```js
const { chromium } = require('playwright'); // hoặc 'playwright-core'
const res = (await axios.get(`${BASE}/profiles/start/${profileId}`)).data;
const browser = await chromium.connectOverCDP(res.data.websocket_debugging_url);
const context = browser.contexts()[0];               // context sẵn có của profile
const page = context.pages()[0] || await context.newPage();
await page.goto('https://google.com');
await browser.close();                                // chỉ ngắt CDP, không tắt trình duyệt
```

### Python
```python
res = requests.get(f"{BASE}/profiles/start/{profile_id}").json()
with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp(res["data"]["websocket_debugging_url"])
    context = browser.contexts[0]                    # context sẵn có của profile
    page = context.pages[0] if context.pages else context.new_page()
    page.goto("https://google.com")
    browser.close()
```

- Lấy context/page **có sẵn** của profile (`browser.contexts()[0]`), đừng tạo
  context mới.
- `browser.close()` của Playwright chỉ **ngắt kết nối CDP**, không đóng trình
  duyệt GPM Login — muốn đóng hẳn gọi `GET /profiles/stop/{id}`.

Chi tiết tham số body/query đầy đủ (kể cả snippet Playwright đầy đủ và toàn bộ
field fingerprint của profile) xem `reference.md`.
