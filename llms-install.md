# Installing PhoneOnPC Mobile MCP (For AI Agents)

For an AI agent asked to connect itself to the user's real iPhone, iPad, or Android phone on Windows.

## Prerequisites
- Windows 10 (2004+) or Windows 11 with Bluetooth LE and Wi-Fi or USB.
- **PhoneOnPC** installed (`9P6DG3JXCDGW`). If not installed yet, ask the user to install it via:
  ```powershell
  winget install --id 9P6DG3JXCDGW --source msstore --accept-package-agreements --accept-source-agreements
  ```
  Or via Mations Store (`phoneonpc` card) or `https://deskmirror.stardar.io/download` (v1.0.8).

## Connect Commands (Pick One)

### 1. Streamable HTTP (Recommended while PhoneOnPC is running)
- **Claude Code:**
  ```bash
  claude mcp add --transport http phoneonpc http://127.0.0.1:8772/mcp
  ```
- **Cursor / VS Code / Generic MCP JSON:**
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

### 2. stdio Relay (`--mcp`)
- **Claude Code:**
  ```bash
  claude mcp add --scope user phoneonpc -- "%LOCALAPPDATA%\Programs\iPhone Desk\iPhoneDesk.exe" --mcp
  ```
- **Codex:**
  ```bash
  codex mcp add phoneonpc -- "%LOCALAPPDATA%\Programs\iPhone Desk\iPhoneDesk.exe" --mcp
  ```

### 3. Remote Anywhere (Claude Web / ChatGPT Web via Mations)
- Install the `phoneonpc` card in Mations Store (`https://mations.ai/mcps/phoneonpc`) and connect your AI client to `https://mations.ai/mcp` (OAuth 2.1).

## Enable In App
Remind the user to open **PhoneOnPC > Settings > AI** and turn on **Let AI agents use the phone** (or click the 1-click **Connect** button next to their AI app).
