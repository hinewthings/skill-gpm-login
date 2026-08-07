# GPM Login API — Reference đầy đủ

Base URL: `http://localhost:9495/api/v1`

---

## Profiles

### GET `/profiles` — Danh sách profile
Query: `page` (1), `page_size` (30), `search` (""), `sort` (0).
`data` là object phân trang; item **không** kèm `fingerprint`.

Ví dụ item:
```json
{
  "id": "37f783ac-2635-4d53-ab8d-a300c790ecdc",
  "name": "Profile 01",
  "group_id": "all",
  "storage_path": "C:\\GPMLogin\\profiles\\37f7...",
  "raw_proxy": "socks5://127.0.0.1:5000",
  "browser": { "name": "chrome", "version": "137.0.7151.41" },
  "os": "windows",
  "note": "",
  "created_at": "2026-06-08 10:00:00",
  "updated_at": "2026-06-08 10:00:00",
  "tags": []
}
```

### GET `/profiles/{id}` — Chi tiết 1 profile
Trả về profile kèm object `fingerprint` đầy đủ.

### POST `/profiles/create` — Tạo profile
Chỉ `name` bắt buộc. Field bỏ qua/null → dùng mặc định, fingerprint random.

### POST `/profiles/update/{id}` — Cập nhật profile
Cùng bộ field như create. Field bỏ qua/null → **giữ nguyên** giá trị cũ (không reset).

#### Bộ field body của profile (create & update)

| Field | Kiểu | Mô tả |
|-------|------|-------|
| `name` | string | Tên profile. **Bắt buộc khi create.** |
| `group_id` | string | ID group chứa profile. |
| `raw_proxy` | string | Chuỗi proxy (vd `socks5://ip:port`). Rỗng = không proxy. Hỗ trợ `ip:port`, `ip:port:user:pass`, hoặc kèm scheme `http://`/`socks5://`. |
| `bypass_proxy_extensions` | string | Danh sách domain bỏ qua proxy. |
| `browser_type` | enum | `1`=chrome, `2`=firefox, `3`=edge, `4`=opera, `5`=brave. Mặc định chrome. |
| `browser_version` | string | Phiên bản trình duyệt (xem `/browsers/versions`). Mặc định bản mới nhất. |
| `os_type` | enum | `1`=Windows, `2`=macOS Intel, `3`=macOS ARM, `4`=Linux, `5`=Android. Mặc định OS hiện tại. |
| `custom_user_agent` | string | User-Agent tuỳ chỉnh. Đặt = bật override UA thủ công. |
| `task_bar_title` | string | Tiêu đề cửa sổ trên taskbar. |
| `webrtc_mode` | enum | `1`=Theo IP, `2`=Cố định, `3`=Thật, `4`=Tắt. |
| `fixed_webrtc_public_ip` | string | IP công khai cố định cho WebRTC. Bắt buộc khi `webrtc_mode=2`. |
| `port_protect` | string | Danh sách cổng được bảo vệ (port-scan protection). |
| `geolocation_mode` | enum | `1`=Cho phép, `2`=Hỏi, `3`=Chặn. |
| `canvas_mode` | enum | `1`=Nhiễu, `2`=Thật, `3`=Chặn. |
| `client_rect_mode` | enum | `1`=Nhiễu, `2`=Thật. |
| `webgl_image_mode` | enum | `1`=Nhiễu, `2`=Thật. |
| `webgl_metadata_mode` | enum | `1`=Giả lập, `2`=Thật. |
| `audio_mode` | enum | `1`=Nhiễu, `2`=Thật. |
| `is_masked_media` | bool | `true` = giả lập danh sách thiết bị media (camera/mic/loa). Mặc định false. |
| `font_mode` | enum | `1`=Giả lập, `2`=Thật. |
| `timezone_base_on_ip` | bool | `true` = múi giờ tự theo IP proxy. Mặc định true. |
| `timezone` | string | Múi giờ cố định (vd `Asia/Ho_Chi_Minh`). Đặt khi `timezone_base_on_ip=false`. |
| `is_language_base_on_ip` | bool | `true` = ngôn ngữ tự theo IP proxy. Mặc định true. |
| `fixed_language` | string | Ngôn ngữ cố định (vd `vi`, `en`, `zh`). Đặt khi `is_language_base_on_ip=false`. |
| `startup_urls` | string | URL tự mở khi khởi động (nhiều URL ngăn bằng xuống dòng). |
| `note` | string | Ghi chú cho profile. |

Ví dụ body:
```json
{
  "name": "Test profile from api",
  "group_id": null,
  "raw_proxy": "socks5://127.0.0.1:5000",
  "browser_type": 1,
  "browser_version": "137.0.7151.41",
  "os_type": 1,
  "canvas_mode": 1,
  "timezone_base_on_ip": true,
  "is_language_base_on_ip": true,
  "note": null
}
```

### GET `/profiles/delete/{id}` — Xoá profile
Query: `mode` = `soft` (thùng rác, khôi phục được — mặc định) hoặc `hard`
(xoá vĩnh viễn cả dữ liệu trên đĩa).

### GET `/profiles/start/{id}` — Mở trình duyệt
Query:
| Param | Kiểu | Mặc định | Mô tả |
|-------|------|----------|-------|
| `remote_debugging_port` | int | cổng trống ngẫu nhiên | Chỉ định cổng remote debugging. |
| `window_scale` | double | 1 | Tỉ lệ zoom cửa sổ, vd `0.8`. |
| `window_pos` | string | — | Vị trí `x,y`, vd `100,100`. |
| `window_size` | string | — | Kích thước `rộng,cao`, vd `800,600`. |
| `skip_proxy_check` | bool | false | `true` = bỏ qua kiểm tra proxy trước khi mở. |
| `addition_args` | string | — | Tham số dòng lệnh thêm cho Chromium, vd `--mute-audio`. |

Response:
```json
{
  "success": true,
  "data": {
    "profile_id": "7798d4ca-a002-4a52-9223-5140c68667bc",
    "driver_path": "C:\\GPMLogin\\drivers\\chromedriver.exe",
    "remote_debugging_port": 40444,
    "websocket_debugging_url": "ws://127.0.0.1:40444/devtools/browser/abc-123",
    "addition_info": {
      "process_id": 12345,
      "profile_name": "Profile 01",
      "window_handle": 1180736,
      "exec_time": 1200
    }
  },
  "message": "OK",
  "sender": "GPMLogin Global v1.0.0"
}
```
- Puppeteer/Playwright: connect qua `websocket_debugging_url`.
- Selenium: `debuggerAddress = 127.0.0.1:{remote_debugging_port}`.
- Profile đã mở sẵn → trả kết quả cache (không mở lại).

### GET `/profiles/stop/{id}` — Đóng trình duyệt
Không param. Trả `data: null`.

### GET `/browsers/versions` — Danh sách phiên bản trình duyệt
```json
{ "success": true, "data": { "chromium": ["137.0.7151.41", "..."], "firefox": ["128.0", "..."] } }
```

---

## Groups

### GET `/groups` — Danh sách (query: `page`, `page_size`, `search`, `sort`)
### GET `/groups/{id}` — Chi tiết 1 group
### POST `/groups/create`
| Field | Kiểu | Bắt buộc | Mô tả |
|-------|------|----------|-------|
| `name` | string | Có | Tên group. |
| `sort_order` | int | Không | Thứ tự hiển thị (nhỏ = lên trên). Mặc định 0. |

⚠️ Postman cũ dùng key `order`; bản hiện tại dùng `sort_order`.

### POST `/groups/update/{id}`
Body `name` (bắt buộc), `sort_order` (chỉ áp dụng khi > 0).
### GET `/groups/delete/{id}`

---

## Proxies

### GET `/proxies` — Danh sách (query: `page`, `page_size`, `search`, `sort`)
### GET `/proxies/{id}` — Chi tiết 1 proxy
### POST `/proxies/create`
| Field | Kiểu | Bắt buộc | Mô tả |
|-------|------|----------|-------|
| `raw_proxy` | string | Có | Chuỗi proxy. Hỗ trợ `ip:port`, `ip:port:user:pass`, hoặc kèm scheme `http://`/`socks5://`. |

### POST `/proxies/update/{id}` — Body `raw_proxy` (bắt buộc)
### GET `/proxies/delete/{id}`

---

## Extensions

### GET `/extensions` — Danh sách extension (mảng, không phân trang)
```json
{ "success": true, "data": [ { "id": "9d30...", "name": "uBlock Origin", "version": "1.54.0", "is_active": true } ] }
```

### GET `/extensions/update-state/{id}` — Bật/tắt extension
Query:
| Param | Kiểu | Bắt buộc | Mô tả |
|-------|------|----------|-------|
| `active` | bool | Có | `true`=bật, `false`=tắt. |
| `applied_group_ids` | string | Không | ID group ngăn bằng dấu phẩy (`id1,id2`) để áp dụng riêng. Bỏ qua = toàn cục. |


---

## Điều khiển trình duyệt bằng Playwright

Sau khi `GET /profiles/start/{id}`, dùng `websocket_debugging_url` để connect
qua CDP (`connectOverCDP`). GPM Login chạy trên nền Chromium nên dùng
`chromium.connectOverCDP`.

### Node.js (`playwright` hoặc `playwright-core`)

```js
const axios = require('axios');
const { chromium } = require('playwright'); // hoặc 'playwright-core'

async function run() {
  const base = 'http://localhost:9495/api/v1';
  const profileId = '37f783ac-2635-4d53-ab8d-a300c790ecdc';

  // 1) Mở profile
  const { data: res } = await axios.get(`${base}/profiles/start/${profileId}`);
  if (!res.success) throw new Error(res.message);

  const wsUrl = res.data.websocket_debugging_url;

  // 2) Kết nối Playwright qua CDP
  const browser = await chromium.connectOverCDP(wsUrl);
  const context = browser.contexts()[0];          // context sẵn có của profile
  const page = context.pages()[0] || await context.newPage();

  // 3) Tự động hoá
  await page.goto('https://google.com');
  console.log(await page.title());

  // 4) Ngắt kết nối (KHÔNG dùng browser.close() nếu muốn giữ trình duyệt mở)
  await browser.close();

  // 5) Đóng profile qua API
  await axios.get(`${base}/profiles/stop/${profileId}`);
}

run();
```

### Python (`playwright.sync_api`)

```python
import requests
from playwright.sync_api import sync_playwright

BASE = "http://localhost:9495/api/v1"
profile_id = "37f783ac-2635-4d53-ab8d-a300c790ecdc"

# 1) Mở profile
res = requests.get(f"{BASE}/profiles/start/{profile_id}").json()
assert res["success"], res["message"]
ws_url = res["data"]["websocket_debugging_url"]

# 2) Kết nối + tự động hoá
with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp(ws_url)
    context = browser.contexts[0]                 # context sẵn có của profile
    page = context.pages[0] if context.pages else context.new_page()
    page.goto("https://google.com")
    print(page.title())
    browser.close()                               # chỉ ngắt kết nối CDP

# 3) Đóng profile qua API
requests.get(f"{BASE}/profiles/stop/{profile_id}")
```

### Lưu ý Playwright

- Dùng `connectOverCDP(websocket_debugging_url)` — **không** dùng
  `chromium.launch()` vì trình duyệt đã do GPM Login khởi chạy (giữ nguyên
  fingerprint, proxy, cookie).
- Lấy context/page **có sẵn** của profile (`browser.contexts()[0]`) thay vì tạo
  context mới, để thao tác đúng trên session profile.
- `browser.close()` của Playwright chỉ **ngắt kết nối CDP**, không tắt trình
  duyệt GPM Login. Muốn đóng hẳn thì gọi `GET /profiles/stop/{id}`.
- Nếu chỉ có `remote_debugging_port`, ghép URL:
  `http://127.0.0.1:{remote_debugging_port}` rồi `connectOverCDP` cũng được.
