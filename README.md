<p align="left">
  <a href="https://phoneonpc.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://phoneonpc.com/wordmark-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://phoneonpc.com/wordmark-light.png" />
      <img alt="PhoneOnPC" src="https://phoneonpc.com/wordmark-light.png" height="36" />
    </picture>
  </a>
</p>

# PhoneOnPC MCP - Give Claude a Real iPhone & Android on Windows (No Mac, No Xcode, No $99/mo Farm)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Live%20(9P6DG3JXCDGW)-0078D6.svg)](https://apps.microsoft.com/detail/9P6DG3JXCDGW)
[![MCP Tools: 39](https://img.shields.io/badge/MCP%20Tools-39-0558EE.svg)](https://phoneonpc.com/claude-iphone-mcp)
[![Add to Cursor](https://img.shields.io/badge/Cursor-1--Click%20Install-000000.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=phoneonpc&config=eyJ1cmwiOiJodHRwOi8vMTI3LjAuMC4xOjg3NzIvbWNwIn0%3D)
[![Add to VS Code](https://img.shields.io/badge/VS%20Code-1--Click%20Install-007ACC.svg)](https://vscode.dev/redirect/mcp/install?name=phoneonpc&config=eyJ0eXBlIjoiaHR0cCIsInVybCI6Imh0dHA6Ly8xMjcuMC4wLjE6ODc3Mi9tY3AifQ%3D%3D)

Let **Claude Code, Claude Desktop, ChatGPT, Cursor, Codex, VS Code Copilot, and Antigravity** see and control your **real physical iPhone, iPad, and Android phones** directly from **Windows 10/11** - using your normal Claude subscription instead of API credits.

- **Zero Mac, Zero Xcode, Zero WebDriverAgent, Zero Jailbreak:** Works on stock iOS 16+ over built-in Screen Mirroring + standard Bluetooth pairing (nothing installed on your iPhone).
- **Works on Android Too:** Wireless Smart View / Miracast + Bluetooth (no Developer Mode required) or optional USB ADB.
- **90-Second Setup:** Install from Microsoft Store (`9P6DG3JXCDGW`) or [phoneonpc.com/download](https://phoneonpc.com/download), flip one switch, and connect Claude.
- **60-Day Full Free Trial ($0, No Card) - Then $9/mo Solo, $19/mo Duo, or $35/mo Unlimited:** Start with 14 days without an account + 60 days completely free, then scale up to unlimited real phones on your own Windows PC instead of paying $99/month per phone on a cloud phone farm.

Full guide & playbooks: **[phoneonpc.com/claude-iphone-mcp](https://phoneonpc.com/claude-iphone-mcp)** | Plans & billing: **[phoneonpc.com/billing](https://phoneonpc.com/billing)**

---

## Why Developers Switch from Xcode/WDA & $99/mo Phone Farms

| Requirement / Cost | **PhoneOnPC (Windows)** | Mac + Xcode + WebDriverAgent DIY | Hosted Cloud iPhone Farm |
|---|---|---|---|
| **Computer needed** | **Any Windows 10/11 PC** | Mac / Mac mini ($600+) | Rented rack (not your phone) |
| **Xcode / Apple Dev Cert** | **None** | Full Xcode + $99/yr cert (or expires every 7 days) | Managed on rack |
| **App on iPhone / Dev Mode** | **None (100% stock iOS)** | WebDriverAgent + Developer Mode + USB cable | Pre-installed |
| **Setup time** | **90 seconds** | 1-2 hours (Xcode, Postgres, Appium, 4 daemons) | 1-2 days + onboarding call |
| **Supported platforms** | **iPhone + iPad + Android (39 tools)** | iPhone only | iPhone only |
| **Cost for 1 real iPhone** | **60 days free, then $9/mo ($69/yr)** | Mac + $99/yr Apple Dev | $99/month ($1,188/yr) |
| **Cost for 3+ / 8 real iPhones** | **$35/month Unlimited ($279/yr)** | Mac + USB hubs + WDA signing maintenance | $792/month ($9,504/yr) |

---

## Quick Start (90 Seconds)

### 1. Install PhoneOnPC on Windows 10/11 (Free for 2 Months, No Card)

```powershell
winget install --id 9P6DG3JXCDGW --source msstore --accept-package-agreements --accept-source-agreements
```

Or install directly from **[Microsoft Store](https://apps.microsoft.com/detail/9P6DG3JXCDGW)** or direct `.exe` at **[phoneonpc.com/download](https://phoneonpc.com/download)**.

### 2. Pair Your Phone Once & Enable Local AI Control

Pair your iPhone (or Android) once in PhoneOnPC, then enable **Settings > AI Agents > Allow AI Agents**.
(AI control stays OFF by default and pauses immediately the moment you move your physical mouse.)

### 3. Connect Your AI Client

**Claude Code (Streamable HTTP):**
```bash
claude mcp add --transport http phoneonpc http://127.0.0.1:8772/mcp
```

**Claude Desktop (`claude_desktop_config.json` - stdio):**
```json
{
  "mcpServers": {
    "phoneonpc": {
      "command": "C:\\Users\\<YOUR_USER>\\AppData\\Local\\Programs\\iPhone Desk\\iPhoneDesk.exe",
      "args": ["--mcp"]
    }
  }
}
```

**Cursor / VS Code (`.mcp.json`):**
```json
{
  "mcpServers": {
    "phoneonpc": {
      "type": "http",
      "url": "http://127.0.0.1:8772/mcp"
    }
  }
}
```

**Codex CLI:**
```bash
codex mcp add phoneonpc -- "%LOCALAPPDATA%\Programs\iPhone Desk\iPhoneDesk.exe" --mcp
```

**Antigravity:**
```bash
agy plugin install https://github.com/adanuk231/phoneonpc-mcp
```

---

## 5 Ready-to-Paste Claude Playbooks

1. **iMessage & WhatsApp Triage:** `"Open Messages on my iPhone, check unread threads from today, summarize customer questions, and draft replies for my approval."`
2. **Cross-Platform Mobile QA (iPhone + Android):** `"Open our app on both my iPhone and Android windows, walk through signup and checkout on each device, capture screenshots of any UI bugs, and report the diff."`
3. **Instagram & TikTok Content Prep:** `"Open Instagram on my iPhone, open Drafts, verify caption and tags on the latest reel, and pause right on the final Share screen for my review."`
4. **Instant 2FA & Receipt Capture:** `"Read the latest verification code from Messages on my iPhone and copy it to my Windows clipboard."`
5. **Multi-Phone Desk Check (Duo / Unlimited):** `"List all connected phones, check active app and status on each device, and run my saved Gesture Studio check across devices 1 to 4."`

---

## All 39 Built-In MCP Tools

- **Screen & Vision:** `screenshot`, `record_screen`, `inspect_recording`, `ui_tree`, `page`, `find`, `status`, `list_devices`, `wait_idle`
- **Touch & Input:** `tap`, `tap_text`, `tap_element`, `double_tap`, `long_press`, `swipe`, `scroll`, `scroll_until`, `type_text`, `press_key`, `move_pointer`, `clipboard`
- **System & Apps:** `open_app`, `open_url`, `apps`, `close_app`, `home`, `back`, `app_switcher`, `control_center`, `notification_center`, `spotlight`, `media`, `motion`
- **Multi-Finger Gestures & Desk:** `gestures`, `run_gesture`, `set_gesture`, `desk_window`, `airplay_mirror`, `reconnect`
- **Android Developer Bridge (Optional):** `adb`, `logcat`

---

## Glama MCP Listing

Explore PhoneOnPC MCP tools, inspect metadata, and test with MCP Inspector on Glama:

<a href="https://glama.ai/mcp/servers/@adanuk231/phoneonpc-mcp">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/@adanuk231/phoneonpc-mcp/badge" alt="PhoneOnPC MCP server" />
</a>

- Browse all 39 tools and schema details on [Glama MCP Directory](https://glama.ai/mcp/servers/@adanuk231/phoneonpc-mcp)
- Inspect live server card at [phoneonpc.com/.well-known/mcp/server-card.json](https://phoneonpc.com/.well-known/mcp/server-card.json)
- Full machine-readable docs: [phoneonpc.com/llms-full.txt](https://phoneonpc.com/llms-full.txt)

---

## Pricing (Transparent, No Surprises)

- **14 Days No Account + 60-Day Full Free Trial ($0, no credit card):** Full mouse & keyboard control, original photo drag-out, shared clipboard, and all 39 local MCP tools.
- **Solo ($9/mo or $69/yr):** 1 live phone or tablet on 1 Windows PC.
- **Duo ($19/mo or $149/yr):** 2 live devices side by side + Remote Anywhere (Claude Web & ChatGPT Web via Mations).
- **Unlimited ($35/mo or $279/yr):** Unlimited live phones & iPads side by side + up to 5 Windows PCs + Remote Anywhere -> **[Compare plans at phoneonpc.com/billing](https://phoneonpc.com/billing)**

## Privacy & Security

- 100% local over your Wi-Fi or USB cable (`127.0.0.1:8772/mcp`). Zero cloud screenshot relay.
- AI control is disabled by default; moving your physical mouse pauses agent input immediately.
- Privacy policy: [phoneonpc.com/privacy](https://phoneonpc.com/privacy)

## License

Companion configs, skill, and documentation are MIT licensed ([LICENSE](LICENSE)). PhoneOnPC desktop application is published by STARDAR on Microsoft Store (`9P6DG3JXCDGW`).
