---
name: iphone
description: Control the user's real iPhone, iPad, and Android phones through DeskMirror (iPhone Desk) on their Windows PC — read the live screen in ~45ms via the bilingual (English/Hebrew) ACR + UI-to-px semantic renderer (`screen`), take screenshots, tap by text or pixel, swipe, type in any language via Typex (`Alt+Shift`), use the two-way shared clipboard tray (`clipboard`), and play multi-finger Gesture Studio timelines.
---

# Using iPhone, iPad & Android via DeskMirror

The `iphone-desk` MCP server drives the user's real iPhone, iPad, and Android phones mirrored onto their Windows PC. Nothing is installed on the phone and no Developer Mode is required (uses built-in iOS Screen Mirroring + Android Smart View/Miracast + Bluetooth LE HID mouse, touch, and keyboard, with optional USB/Wi-Fi ADB Developer Mode on Android).

## 1. Fast Start (`list_devices` & `screen`)
1. Call `list_devices` (or `status`) to see connected iPhone, iPad, and Android phones and whether AI control is enabled.
   - If AI control is off: ask the user to enable **Settings › AI › Let AI agents use the phone** in DeskMirror.
2. **Use `screen` first — `screenshot` is the second option:**
   - Call `screen` (with optional `grid: true` for an ASCII spatial layout map).
   - `screen` runs the bilingual (`en-US` + `he` RTL/LTR) ACR + UI-to-px structural renderer in ~45 ms, returning a compact semantic layout (TopBar, Content, BottomBar, buttons, pills, toggles, text inputs, and exact `[x, y]` tap centers) in ~350 tokens with zero image-token overhead.
   - Only call `screenshot` when you need to inspect photos, artwork, or unlabelled visual graphics.

## 2. Acting on Devices
- Pass `device: "primary"` (or `"iphone"`, `"android"`, or the device's serial/friendly name from `list_devices`) to target a specific phone when multiple phones sit side by side.
- Coordinates are in reference screen space (iPhone: `x` 0..400, `y` 0..870; Android: reported in `screen` header).
- Prefer `tap_text("Settings")` or the exact `[x, y]` center reported by `screen` / `find("")`.
- Open apps with `open_app("WhatsApp")`. Navigation tools: `home`, `back`, `app_switcher`, `control_center`, `notification_center`, `spotlight`, `page("left"|"right")`.
- Typing: tap the input field first, then call `type_text("...")`. Typex handles English, Hebrew, and international RTL/LTR scripts automatically. Line breaks never auto-submit; press `press_key("enter")` explicitly when asked to send.
- Shared Clipboard & OCR Grab: `clipboard(action: "get"|"set"|"history"|"grab_screen", region: [x1,y1,x2,y2])` reads or sets the shared clip tray or extracts unselectable text directly off the phone screen.
- Multi-finger gestures: `gestures`, `run_gesture(name)`, `set_gesture(...)` play 1-to-5 finger timelines from Gesture Studio.

## 3. Safety & Care
This is the user's personal phone with their real messages, accounts, and payments.
- Never send a message, post, purchase, delete, or change sensitive settings unless the user explicitly asked for it.
- Moving the physical PC mouse immediately yields control back to the user.
