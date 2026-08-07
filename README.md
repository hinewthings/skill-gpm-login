# GPM Login Local API Skill / Workflow 🚀

Bộ Skill/Workflow và Prompt chuyên dụng giúp các AI Coding Agent (**Claude Code**, **Antigravity**, **Codex**, **OpenCode**, **Cursor**, **Windsurf**...) thao tác tự động hóa với **GPM Login Local API** (`http://localhost:9495/api/v1`).

---

## 📌 Tính năng chính

- 🤖 **Tự động quản lý Profile:** Tạo mới, xem chi tiết, cập nhật cấu hình fingerprint, xoá soft/hard.
- 🚀 **Khởi chạy & Đóng trình duyệt:** Mở profile antidetect, nhận cổng `remote_debugging_port` & `websocket_debugging_url`.
- 🌐 **Điều khiển tự động hóa (Automation):** Dễ dàng tích hợp với Selenium (Python), Puppeteer (Node.js), Playwright.
- 🔐 **Quản lý Proxy, Group & Extension:** Gán Proxy, phân nhóm Profile, bật/tắt tiện ích mở rộng qua code.

---

## 📂 Cấu trúc Repository

```text
.
├── README.md                           # Hướng dẫn chi tiết & cài đặt
├── .gitignore                          # Cấu hình bỏ qua file tạm
├── .agents/skills/gpm-login/           # Antigravity & Open standard AI Agents
│   ├── SKILL.md
│   └── reference.md
├── .antigravity/workflows/             # Antigravity Workflow
│   └── gpm-login.md
├── .claude/skills/gpm-login/           # Claude Code Agent Skill
│   ├── SKILL.md
│   └── reference.md
├── .codex/prompts/                     # OpenAI Codex Prompt
│   └── gpm-login.md
└── .opencode/                          # OpenCode Skill & Command
    ├── command/gpm-login.md
    └── skill/gpm-login/
        ├── SKILL.md
        └── reference.md
```

---

## 🛠️ Cài đặt & Sử dụng

### 1. Cài đặt vào Project của bạn
Copy thư mục tương ứng từ repo này vào thư mục dự án của bạn:

| Công cụ AI Agent | Vị trí copy vào Project | Cách kích hoạt / Gọi lệnh |
|------------------|--------------------------|----------------------------|
| **Antigravity** | `.agents/skills/gpm-login/` hoặc `.antigravity/workflows/` | Tự động nhận diện skill, hoặc gõ `/gpm-login` |
| **Claude Code** | `.claude/skills/gpm-login/` | Tự động kích hoạt theo `description`, hoặc `/gpm-login` |
| **OpenCode** | `.opencode/skill/gpm-login/` + `.opencode/command/gpm-login.md` | Tự động nhận diện skill, hoặc lệnh `/gpm-login` |
| **Codex** | `.codex/prompts/gpm-login.md` | Lệnh `/gpm-login <yêu cầu>` |

### 2. Cài đặt Global (Sử dụng cho tất cả dự án)
Nếu muốn AI Agent của bạn luôn có sẵn skill này ở bất kỳ đâu trên máy tính:
- **Claude Code:** Copy vào `~/.claude/skills/gpm-login/`
- **Antigravity / Standard Agents:** Copy vào `~/.gemini/antigravity/skills/gpm-login/` hoặc `~/.agents/skills/gpm-login/`
- **Codex:** Copy vào `~/.codex/prompts/`
- **OpenCode:** Copy vào `~/.config/opencode/`

---

## ⚡ Tóm tắt GPM Login API

* **Base URL:** `http://localhost:9495/api/v1` (Không cần API Key / Token)
* **Port động:** Nếu port `9495` bị chiếm, GPM Login tự chọn cổng ngẫu nhiên (8000–10000) và ghi cổng thực vào file `http.port` tại thư mục app data.
* **Yêu cầu:** Ứng dụng GPM Login phải đang chạy trên máy local.

### Quick Start Code Snippet

#### Python (Selenium)
```python
import requests
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

# Mở profile qua API
profile_id = "37f783ac-2635-4d53-ab8d-a300c790ecdc"
res = requests.get(f"http://localhost:9495/api/v1/profiles/start/{profile_id}").json()

if res.get("success"):
    port = res["data"]["remote_debugging_port"]
    chrome_options = Options()
    chrome_options.add_experimental_option("debuggerAddress", f"127.0.0.1:{port}")
    
    driver = webdriver.Chrome(options=chrome_options)
    driver.get("https://facebook.com")
```

#### Node.js (Puppeteer)
```javascript
const axios = require('axios');
const puppeteer = require('puppeteer-core');

async function run() {
  const profileId = '37f783ac-2635-4d53-ab8d-a300c790ecdc';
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

#### Node.js (Playwright)
```javascript
const axios = require('axios');
const { chromium } = require('playwright'); // hoặc 'playwright-core'

async function run() {
  const profileId = '37f783ac-2635-4d53-ab8d-a300c790ecdc';
  const { data } = await axios.get(`http://localhost:9495/api/v1/profiles/start/${profileId}`);

  if (data.success) {
    // Attach vào trình duyệt GPM Login qua CDP (KHÔNG dùng chromium.launch())
    const browser = await chromium.connectOverCDP(data.data.websocket_debugging_url);
    const context = browser.contexts()[0];             // context sẵn có của profile
    const page = context.pages()[0] || await context.newPage();
    await page.goto('https://google.com');
    console.log(await page.title());
    await browser.close();                             // chỉ ngắt CDP, không tắt trình duyệt
  }
}
run();
```

#### Python (Playwright)
```python
import requests
from playwright.sync_api import sync_playwright

profile_id = "37f783ac-2635-4d53-ab8d-a300c790ecdc"
res = requests.get(f"http://localhost:9495/api/v1/profiles/start/{profile_id}").json()

if res.get("success"):
    ws_url = res["data"]["websocket_debugging_url"]
    with sync_playwright() as p:
        browser = p.chromium.connect_over_cdp(ws_url)
        context = browser.contexts[0]                  # context sẵn có của profile
        page = context.pages[0] if context.pages else context.new_page()
        page.goto("https://google.com")
        print(page.title())
        browser.close()

    # Đóng hẳn profile qua API
    requests.get(f"http://localhost:9495/api/v1/profiles/stop/{profile_id}")
```

> 💡 **Playwright:** luôn dùng `connectOverCDP` / `connect_over_cdp` với
> `websocket_debugging_url` (không `chromium.launch()`) để giữ nguyên
> fingerprint/proxy/cookie. `browser.close()` chỉ ngắt CDP — muốn đóng trình
> duyệt hãy gọi `GET /profiles/stop/{id}`.

---

## 🔄 Hướng dẫn Cập nhật (Update) trong tương lai

Khi có thay đổi hoặc nâng cấp API từ GPM Login:
1. Clone repo về máy:
   ```bash
   git clone git@github.com:hinewthings/skill-gpm-login.git
   ```
2. Chỉnh sửa thông tin API trong các file `SKILL.md` và `reference.md`.
3. Commit và Push phiên bản mới lên GitHub:
   ```bash
   git add .
   git commit -m "Update API endpoint v1.x"
   git push origin main
   ```

---

## 📖 Tài liệu tham khảo
- Documentation chính thức GPM Login: [https://api-docs.gpmloginapp.com/](https://api-docs.gpmloginapp.com/)
