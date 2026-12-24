---
name: iphone
description: Companion bridge for the user's own Bluetooth-paired iPhone, iPad, and Android devices mirrored in PhoneOnPC on their Windows PC. Read live screens via bilingual (English/Hebrew) ACR UI-to-px vision, inspect mobile QA builds, share clipboard text, and replay user-approved Gesture Studio workflows.
---

# Using Your Own iPhone, iPad & Android via PhoneOnPC

The `phoneonpc` MCP server connects to the user's own physical iPhone, iPad, and Android devices mirrored onto their Windows 10/11 PC in PhoneOnPC (locally at `http://127.0.0.1:8772/mcp` or remotely via the user's paired Mations door at `https://mations.ai/mcp`). Zero app is installed on the phone and no jailbreak or Developer Mode is required.

## 1. Fast Start (`list_devices`, `status`, `ui_tree`)
1. Call `list_devices` (or `status`) to see connected iPhone, iPad, and Android devices and verify AI control is enabled.
   - If AI control is off: ask the user to toggle **Settings > AI > Let AI agents use the phone** inside PhoneOnPC.
2. **Use `ui_tree` / `find` first, `screenshot` when visual inspection is needed:**
   - `ui_tree` runs local bilingual (`en-US` + `he` RTL/LTR) ACR UI-to-pixel extraction in ~200 ms, returning structured text labels and exact `[x, y]` tap centers with minimal tokens.
   - Use `screenshot` (or `record_screen` / `inspect_recording`) when inspecting visual layouts, photos, animations, or unlabeled graphics.

## 2. Acting on Paired Devices
- Pass `device: "primary"` (or `"iphone"`, `"android"`, or the device's friendly name from `list_devices`) when multiple devices sit side by side.
- Prefer `tap_text("Settings")` or `tap_element` using labels from `ui_tree` / `find`.
- Launch apps with `open_app("WhatsApp")` or open links with `open_url("https://...")`.
- Typing: focus the target field, then call `type_text("...")`. Typex handles English and Hebrew layout switching automatically and never auto-submits unless `press_key("enter")` is explicitly requested.
- Shared Clipboard: `clipboard(action: "get"|"set"|"history"|"grab_screen")` reads or sets the two-way Windows/phone clip tray.
- Saved multi-touch sequences: `gestures`, `run_gesture(name)`, `set_gesture(...)` replay 1-to-5 finger timelines saved in Gesture Studio.

## 3. User-Owned Hardware Safety Rules
This bridge operates strictly on the user's own paired physical hardware on their desk:
- AI control is OFF by default until the user explicitly enables it in PhoneOnPC Settings.
- Never send a message, post, purchase, delete data, or alter sensitive system/account settings without explicit user confirmation.
- Moving the physical Windows mouse immediately pauses agent input and hands control back to the user.
