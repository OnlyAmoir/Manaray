# Manaray

A compact, liquid-glass desktop proxy client for Windows, powered by a bundled Xray core. Manaray sits in a small 9:16 window (450×800) that stays out of your way, and hides to the system tray when closed so your connection keeps running.

## Features

- **Small fixed portrait window** — 450×800 (≈9:16), frameless, not resizable, with only minimize and close in the title bar. Closing hides to the tray; quit from the tray menu or Settings.
- **Liquid-glass UI** with dark, light and system themes.
- **Server import**
  - Share links: `vless://`, `vmess://`, `trojan://`, `ss://`
  - Subscription URLs: plain or Base64 lists, with `subscription-userinfo` and `profile-title` headers read for usage and naming
- **Smart subscription fetching** — if the subscription host is blocked, Manaray automatically retries through:
  1. a running local proxy app it discovers on your machine (v2rayN/xray, Hiddify, sing-box, Clash/mihomo, …),
  2. common local proxy ports,
  3. your currently selected server, using its own core temporarily when no session is active.
- **Routing modes** — Global, Bypass LAN, and Custom (bypass LAN, bypass local domains, block ads & trackers, evaluated top to bottom).
- **System proxy** — one-click Windows proxy setting, reverted on disconnect.
- **TUN mode** — full system traffic capture. If Manaray is not running as administrator, it asks Windows for permission (UAC), closes itself and reopens elevated, reconnecting automatically if a session was active. Canceling the prompt leaves TUN off and restores the previous session.
- **Servers view** — search, group tabs, sort, ping one/all, latency badges, favorites, fastest-server pick.
- **Live dashboard** — connection timer, down/up speed, traffic sparkline, test speed.
- **Settings** — theme, system proxy, TUN mode, connect on launch, launch at login, HTTP/SOCKS5 ports, routing rules.
- **Tray integration** — connect/disconnect and quit from the tray menu.
- **Demo mode** — ships with a demo profile so the UI can be tried without a real server.

## Install

Run `Manaray-Setup-1.0.0.exe` (per-user install, no admin required for normal use; TUN mode elevates on demand). A desktop shortcut and Start-menu entry are created.

> The installer is unsigned, so Windows SmartScreen may show a warning. Choose **More info → Run anyway**.

## Build from source

Requirements: Node.js and npm.

```bash
npm install
npm run fetch-core      # downloads the Xray core into resources/core (already bundled in releases)
npm start               # run in development
npm run pack            # package the unpacked app into dist/Manaray-win32-x64
npm run installer       # build the NSIS installer into release/
```

## Tests

```bash
npm run smoke           # backend checks: link parsing, proxy fetch fallbacks, elevation helpers, system proxy
npm run test:ui         # scripted Electron UI test (run with Electron)
```

## Ports

| Purpose            | Default          |
| ------------------ | ---------------- |
| HTTP proxy         | `127.0.0.1:20809` |
| SOCKS5 proxy       | `127.0.0.1:20808` |
| Core stats API     | `127.0.0.1:20810` |

Ports can be changed in Settings.

## Tech

- Electron 45 (hardware acceleration disabled for low memory/CPU use)
- Bundled Xray-core 26.12.22 with `wintun.dll` for TUN mode
- No runtime npm dependencies

## Data location

State is stored in `%APPDATA%\Manaray` (`manaray.json`). Uninstalling does not delete your data.

## Security notes

- TUN mode requires the `wintun` driver (bundled with the Xray core).
- System proxy changes affect the current Windows user and are reverted when Manaray disconnects.
- Subscription URLs may contain private tokens; Manaray only requests them when you press Fetch/Update.
