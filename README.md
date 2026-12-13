# PhoneOnPC MCP (iPhone Desk MCP) - The First Real iPhone & Android MCP Server on Windows

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6.svg)](https://deskmirror.stardar.io/download)
[![MCP Tools: 37](https://img.shields.io/badge/MCP%20Tools-37-0558EE.svg)](https://deskmirror.stardar.io/mobile-mcp)
[![Add to Cursor](https://img.shields.io/badge/Cursor-1--Click%20Install-000000.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=phoneonpc&config=eyJ1cmwiOiJodHRwOi8vMTI3LjAuMC4xOjg3NzIvbWNwIn0%3D)
[![Add to VS Code](https://img.shields.io/badge/VS%20Code-1--Click%20Install-007ACC.svg)](https://vscode.dev/redirect/mcp/install?name=phoneonpc&config=eyJ0eXBlIjoiaHR0cCIsInVybCI6Imh0dHA6Ly8xMjcuMC4wLjE6ODc3Mi9tY3AifQ%3D%3D)

Let **Claude Code, Claude Desktop, ChatGPT, Cursor, Codex, VS Code Copilot, and Antigravity** see and operate your **real physical iPhone, iPad, and Android phones** right from Windows 10/11 - **no Mac, no Xcode, no jailbreak, no iPhone app, and zero Android Developer Mode required**.

- **The First Real iPhone MCP on Windows:** Live 60 fps AirPlay capture + native Bluetooth LE HID taps, drags, multi-finger gestures, apps, and 120 WPM typing on stock iOS 16+.
- **~200ms Bilingual ACR UI-to-Pixel Vision:** Maps buttons, inputs, English LTR and Hebrew RTL text, and `[ON]/[OFF]` toggles to real coordinates.
- **37 Unified MCP Tools:** Works identically across stock iPhone, iPad, and Android (Miracast/Smart View + BLE HID or smart USB ADB).
- **100% Local Free Forever + Remote Anywhere:** Local `http://127.0.0.1:8772/mcp` is **Free Forever** for 1 phone; unlock **Remote Anywhere (Powered by Mations Cloud Door)** + 2-8 device fleets with Pro.

---

## Quick Start (60 Seconds)

### Option A (Recommended): 1-Click Install in Mations Store (Local + Remote Anywhere)
Install the signed **`phoneonpc`** card inside **Mations Store** (`mations.ai/mcps/phoneonpc`).
- Automatically attaches to a running PhoneOnPC instance or installs PhoneOnPC via Microsoft Store (`9P6DG3JXCDGW`).
- Auto-wires **Claude Desktop, Claude Code, Cursor, ChatGPT Web & Claude Web** via `https://mations.ai/mcp` with zero manual JSON editing.

### Option B: Standalone Windows + Local MCP (`127.0.0.1:8772/mcp`)

1. **Install PhoneOnPC on Windows 10/11** (Microsoft-signed MSIX via `winget` or Store link):
   ```powershell
   winget install --id 9P6DG3JXCDGW --source msstore --accept-package-agreements --accept-source-agreements
   ```
   Or open Microsoft Store directly: [`ms-windows-store://pdp/?productid=9P6DG3JXCDGW`](https://apps.microsoft.com/detail/9P6DG3JXCDGW) | Direct `.exe` (v1.0.8): [deskmirror.stardar.io/download](https://deskmirror.stardar.io/download)

2. **Pair your phone once** (iPhone: 1-plug AirPlay + BLE HID; Android: wireless Smart View/Miracast Consumer Mode or USB ADB) and enable **Settings > AI > Local MCP Server**.

3. **Connect your AI client (Streamable HTTP or stdio):**

   **Claude Code:**
   ```bash
   claude mcp add --transport http phoneonpc http://127.0.0.1:8772/mcp
   ```
   Or via Claude plugin marketplace:
   ```text
   /plugin marketplace add adanuk231/phoneonpc-mcp
   /plugin install phoneonpc@phoneonpc
   ```

   **Cursor / VS Code / Generic MCP JSON (`.mcp.json`):**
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

   **Antigravity:**
   ```bash
   agy plugin install https://github.com/adanuk231/phoneonpc-mcp
   ```

   **Codex / stdio relay:**
   ```bash
   codex mcp add phoneonpc -- "%LOCALAPPDATA%\Programs\iPhone Desk\iPhoneDesk.exe" --mcp
   ```
   *(For AI agents installing automatically, see [llms-install.md](llms-install.md) or [https://deskmirror.stardar.io/llms-full.txt](https://deskmirror.stardar.io/llms-full.txt).)*

---

## Free Forever vs PhoneOnPC Pro

| Capability | **Free Forever ($0)** | **PhoneOnPC Pro ($4.99/mo · $29/yr · $69 once)** |
|---|---|---|
| **Active Live Phones on Windows** | 1 live phone (iPhone or Android) on 1 PC | Up to 8 simultaneous devices (iPhone + iPad + multi-Android) across 2 / 3 / 5 PCs |
| **Local 37-Tool MCP (`127.0.0.1:8772/mcp`)** | **100% Free Forever** | Multi-device parallel MCP orchestration |
| **Core Controls & Single-Phone Photo Drag-Out** | **100% Free Forever** (mouse, Typex 120 WPM EN/HE, HEIC/MOV drag-out) | Full Magnetic Desk (2px snap, `<5ms` BLE KVM, iPad support) |
| **Remote Anywhere (Powered by Mations)** | Local LAN / preview | **Unlimited remote live screen, control & Claude/ChatGPT Web MCP from anywhere** |
| **Unattended Automation & Gesture Packs** | Local Gesture Studio NLE + local presets | Cloud preset sync + Mations Wake-on-Event scheduled runs |

> One unified Pro account works across both [deskmirror.stardar.io/billing](https://deskmirror.stardar.io/billing) and **Mations Store** (verified email sync via `pay-hub`).

---

## 37 Unified MCP Tool Reference

Every action tool automatically returns a fresh post-action screen snapshot when needed and respects human mouse preemption (moving your physical mouse pauses the agent immediately).

| Category | Tools |
|---|---|
| **Discovery & Vision** | `list_devices`, `status`, `screenshot` (supports `region` zoom for tiny text), `ui_tree` (~200ms Bilingual ACR UI-to-px), `find` |
| **Touch & Gestures** | `tap_element`, `tap_text`, `tap`, `double_tap`, `long_press`, `swipe`, `scroll`, `scroll_until`, `motion`, `move_pointer` |
| **Gesture Studio NLE** | `gestures`, `run_gesture`, `set_gesture` (1-to-5 finger multi-touch curves, `.gesture.json` packs) |
| **Typing & Clipboard** | `type_text` (Typex 120 WPM EN/HE layout sync), `press_key`, `clipboard` (32-item Shared Clip Tray) |
| **OS Navigation & Apps** | `home`, `app_switcher`, `notification_center`, `control_center`, `back`, `page`, `spotlight`, `open_app`, `open_url`, `close_app`, `apps`, `media` |
| **System & Android Smart ADB** | `desk_window`, `airplay_mirror`, `reconnect`, `logcat`, `adb`, `wait_idle`, `ai_tips` |

---

## Community Gesture Studio Packs (`gestures/`)

PhoneOnPC exports and imports reusable multi-finger `.gesture.json` timelines (see [`gestures/`](gestures/) for starter packs):
- `gestures/pinch-zoom-in.gesture.json` - Smooth 2-finger pinch-to-zoom-in curve (600ms)
- `gestures/scroll-feed-human.gesture.json` - Natural eased vertical feed scroll with deceleration

PRs adding QA test flows, map navigation gestures, and app macros are welcome!

---

## Privacy, Safety & Open-Core License Boundary

- **100% Local Default:** The local MCP server binds strictly to `127.0.0.1:8772` and stays **OFF** until you explicitly toggle AI control on in Settings.
- **Human-First Override:** Moving your physical mouse immediately pauses agent input. Typing never auto-submits a message without an explicit key press.
- **Passcode Sovereignty:** Remote Anywhere (`mations-door`) never transmits your iOS passcode over the network; Unlock & Share executes locally on your PC.
- **License (Open-Core):**
  - **This repository (`adanuk231/phoneonpc-mcp`)** is **MIT Licensed** (MCP manifests, Claude/Codex/Cursor plugins, tool documentation, agent skill, community Gesture Studio packs, and install shims).
  - **PhoneOnPC Desktop (`iPhoneDesk.exe` / Microsoft Store `9P6DG3JXCDGW`)** is proprietary commercial software published by STARDAR (Adar Anaki). Its AirPlay receiver (`uxplay.exe`) runs cleanly out-of-process under GPL-3.0.

---

## Links

- Website & 37-Tool MCP Docs: [https://deskmirror.stardar.io/mobile-mcp](https://deskmirror.stardar.io/mobile-mcp)
- Direct Windows Installer (v1.0.8): [https://deskmirror.stardar.io/download](https://deskmirror.stardar.io/download)
- MCP Server Card (SEP-1649): [https://deskmirror.stardar.io/.well-known/mcp/server-card.json](https://deskmirror.stardar.io/.well-known/mcp/server-card.json)
- LLM Docs (`llms.txt` / `llms-full.txt`): [https://deskmirror.stardar.io/llms.txt](https://deskmirror.stardar.io/llms.txt)
- Privacy Policy: [https://deskmirror.stardar.io/privacy](https://deskmirror.stardar.io/privacy)
- Microsoft Store: [https://apps.microsoft.com/detail/9P6DG3JXCDGW](https://apps.microsoft.com/detail/9P6DG3JXCDGW)
- Mations Remote MCP: [https://mations.ai/mcp](https://mations.ai/mcp)
