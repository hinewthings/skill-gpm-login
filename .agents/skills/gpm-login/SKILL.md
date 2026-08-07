---
name: gpm-login
description: >-
  Thao tác với GPM Login Local API (HTTP server chạy cục bộ tại localhost:9495)
  để quản lý Profile, Group, Proxy, Extension và mở/đóng trình duyệt antidetect
  qua code. Dùng khi người dùng muốn tạo/chạy/dừng/xoá profile, gán proxy, quản
  lý group/extension, hoặc điều khiển trình duyệt GPM Login bằng
  Selenium/Puppeteer/Playwright.
---

# GPM Login Local API Skill

Skill giúp AI Agent tương tác trực tiếp với **GPM Login Local API** (`http://localhost:9495/api/v1`).

## Tổng quan & Nguyên tắc
- **Base URL:** `http://localhost:9495/api/v1` (hoặc `127.0.0.1:9495`)
- **Authentication:** Không yêu cầu token / API key.
- **Port động:** Nếu port `9495` bị chiếm, đọc cổng thực từ file `http.port` trong thư mục data của GPM Login app (khoảng 8000–10000).
- **Yêu cầu:** GPM Login App phải đang chạy trên máy.

## Cấu trúc Phản hồi JSON
```json
{
  "success": true,
  "data": {},
  "message": "OK",
  "sender": "GPMLogin Global v1.0.0"
}
```
*Lưu ý:* Luôn kiểm tra `success == true` trước khi truy cập `data`.

## Danh sách API chính

### 1. Profiles (`/profiles`)
- `GET /profiles` - Danh sách profile (có phân trang: `page`, `page_size`, `search`, `sort`)
- `GET /profiles/{id}` - Chi tiết 1 profile (bao gồm cấu hình fingerprint)
- `POST /profiles/create` - Tạo profile mới (bắt buộc: `name`)
- `POST /profiles/update/{id}` - Cập nhật profile (null = giữ nguyên)
- `GET /profiles/delete/{id}?mode=soft|hard` - Xoá profile (`soft` = thùng rác, `hard` = xoá đĩa)
- `GET /profiles/start/{id}` - Mở trình duyệt (trả về `remote_debugging_port` và `websocket_debugging_url`)
- `GET /profiles/stop/{id}` - Đóng trình duyệt
- `GET /browsers/versions` - Danh sách phiên bản browser có sẵn

### 2. Groups (`/groups`)
- `GET /groups` - Lấy danh sách nhóm
- `GET /groups/{id}` - Lấy thông tin nhóm
- `POST /groups/create` - Tạo nhóm mới (`name`, `sort_order`)
- `POST /groups/update/{id}` - Cập nhật nhóm
- `GET /groups/delete/{id}` - Xoá nhóm

### 3. Proxies (`/proxies`)
- `GET /proxies` - Danh sách proxy
- `GET /proxies/{id}` - Chi tiết proxy
- `POST /proxies/create` - Tạo proxy mới (`raw_proxy`)
- `POST /proxies/update/{id}` - Cập nhật proxy
- `GET /proxies/delete/{id}` - Xoá proxy

### 4. Extensions (`/extensions`)
- `GET /extensions` - Danh sách tiện ích mở rộng
- `GET /extensions/update-state/{id}?active=true|false` - Bật/Tắt tiện ích

---

## Code Mẫu Tự Động Hóa Trình Duyệt

### Python (Selenium)
```python
import requests
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

# 1. Khởi động Profile qua GPM Login API
profile_id = "YOUR_PROFILE_ID"
res = requests.get(f"http://localhost:9495/api/v1/profiles/start/{profile_id}").json()

if res.get("success"):
    port = res["data"]["remote_debugging_port"]
    
    # 2. Kết nối Selenium vào trình duyệt đã mở
    chrome_options = Options()
    chrome_options.add_experimental_option("debuggerAddress", f"127.0.0.1:{port}")
    driver = webdriver.Chrome(options=chrome_options)
    
    # 3. Thao tác tự động hóa
    driver.get("https://google.com")
    print(driver.title)
```

### Node.js (Puppeteer)
```javascript
const axios = require('axios');
const puppeteer = require('puppeteer-core');

async function run() {
  const profileId = 'YOUR_PROFILE_ID';
  const { data } = await axios.get(`http://localhost:9495/api/v1/profiles/start/${profileId}`);
  
  if (data.success) {
    const wsUrl = data.data.websocket_debugging_url;
    const browser = await puppeteer.connect({ browserWSEndpoint: wsUrl });
    const page = await browser.newPage();
    await page.goto('https://google.com');
  }
}
run();
```

### Node.js (Playwright)
```javascript
const axios = require('axios');
const { chromium } = require('playwright'); // hoặc 'playwright-core'

async function run() {
  const profileId = 'YOUR_PROFILE_ID';
  const { data } = await axios.get(`http://localhost:9495/api/v1/profiles/start/${profileId}`);

  if (data.success) {
    // Kết nối Playwright vào trình duyệt GPM Login qua CDP
    const browser = await chromium.connectOverCDP(data.data.websocket_debugging_url);
    const context = browser.contexts()[0];              // dùng context sẵn có của profile
    const page = context.pages()[0] || await context.newPage();
    await page.goto('https://google.com');
    console.log(await page.title());
    await browser.close();                              // chỉ ngắt CDP, không tắt trình duyệt
  }
}
run();
```

### Python (Playwright)
```python
import requests
from playwright.sync_api import sync_playwright

profile_id = "YOUR_PROFILE_ID"
res = requests.get(f"http://localhost:9495/api/v1/profiles/start/{profile_id}").json()

if res.get("success"):
    ws_url = res["data"]["websocket_debugging_url"]
    with sync_playwright() as p:
        browser = p.chromium.connect_over_cdp(ws_url)   # kết nối qua CDP
        context = browser.contexts[0]                   # context sẵn có của profile
        page = context.pages[0] if context.pages else context.new_page()
        page.goto("https://google.com")
        print(page.title())
        browser.close()
```

> **Playwright + GPM Login:** luôn dùng `connectOverCDP` /
> `connect_over_cdp(websocket_debugging_url)`, **không** dùng `chromium.launch()`
> — để giữ nguyên fingerprint/proxy/cookie do GPM Login khởi chạy. `browser.close()`
> chỉ ngắt kết nối CDP; muốn đóng hẳn hãy gọi `GET /profiles/stop/{id}`.

---
*Xem tài liệu chi tiết tham số API tại `reference.md`.*
