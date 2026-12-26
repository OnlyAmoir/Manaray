# Manaray

**A compact, liquid-glass desktop proxy client for Windows.**  
**یک کلاینت پروکسی دسکتاپ سبک، سریع و شیشه‌ای برای ویندوز.**

[فارسی](#فارسی) · [English](#english)

<p align="center">
  <img src="docs/screenshots/01-dark-servers.png" alt="Manaray dark" width="45%"/>
  <img src="docs/screenshots/08-light-servers.png" alt="Manaray light" width="45%"/>
</p>

---

## فارسی

<div dir="rtl">

### معرفی

**مانارِی** یک اپلیکیشن native ویندوز با .NET 10 WPF است؛ نه Electron، نه WebView. پنجره‌ی ثابت و جمع‌وجور ۴۵۰×۸۰۰ (بدون resize و fullscreen)، دکمه‌های macOS برای بستن و مینیمایز، تم روز و شب، و پالت سبز دقیق `#B4FFA4` روی مشکی. با زدن دکمه‌ی بستن، اپ به سیستم‌تری مینیمایز می‌شود و یک نوتیفیکیشن نمایش می‌دهد و پروکسی در پس‌زمینه فعال می‌ماند.

### ویژگی‌ها

- **پروتکل‌ها:** VLESS (Reality، XHTTP، WS، gRPC، HTTPUpgrade، KCP، QUIC)، VMess، Trojan، Shadowsocks، Hysteria2، TUIC، WireGuard، SOCKS5 و HTTP.
- **دو هسته‌ی همراه:** Xray 26.12.22 برای VLESS/VMess/Trojan/Shadowsocks/SOCKS/HTTP/TUN و sing-box 1.14.3 برای Hysteria2/TUIC/WireGuard/TUN. هسته‌ها فقط هنگام اتصال اجرا می‌شوند و با قطع اتصال متوقف می‌شوند.
- **اشتراک‌ها (Subscriptions):** ایمپورت لینک یا لینک اشتراک، پارس base64/plain، خواندن هدرهای `subscription-userinfo` (مصرف و انقضا)، به‌روزرسانی خودکار، و دریافت مستقیم یا از طریق پروکسی محلی/سرور فعال.
- **مسیریابی (Routing):** قوانین سفارشی دامنه، پسوند دامنه، کلیدواژه، regex، IP/CIDR، پورت، پروتکل و پروسه با اکشن‌های Proxy/Direct/Block؛ به‌علاوه presets عبور از LAN، TLDهای محلی و بلاک تبلیغات. حالت‌ها: Custom، Bypass LAN، Global.
- **یکپارچگی با سیستم:** پروکسی سیستم با backup/restore تنظیمات قبلی ویندوز، حالت TUN با UAC و relaunch، اجرای خودکار با ویندوز، tray icon، مینیمایز به tray با نوتیفیکیشن، و single-instance.
- **عیب‌یابی:** تست real-delay، ping همه، تست سرعت، تست کانفیگ هسته، نمودار ترافیک زنده، تایمر اتصال، لاگ هسته، backup/restore و self-test داخلی.
- **رابط کاربری:** تم تیره/روشن، انیمیشن‌های نرم، overlayهای Import/Add Rule/Log، نوتیفیکیشن‌های toast، و چیدمان فشرده‌ی سایدبار.
- **اینستالر:** `Manaray-Windows-Setup-2.0.0.exe` (Inno Setup) — نصب per-user بدون نیاز به ادمین، شورتکات دسکتاپ و Start Menu، و uninstaller.

### عملکرد

اندازه‌گیری‌شده روی Surface Laptop 3 (Core i5-1035G7، 16 GB RAM، Windows 11) با سرور آزمایشی محلی VLESS:

| حالت | CPU | حافظه |
|---|---|---|
| Idle (پنجره باز) | **0%** | ~16 MB Working Set / ~63 MB Private |
| Connected + polling | **~0.7–1.8%** | ~70–90 MB |
| هدف پروژه | <3% | <150 MB |

### نصب

1. فایل `Manaray-Windows-Setup-2.0.0.exe` را از بخش Releases (یا پوشه‌ی `dist/`) اجرا کنید.
2. نصب در `%LOCALAPPDATA%\Programs\Manaray` انجام می‌شود و نیازی به دسترسی ادمین ندارد.
3. شورتکات‌های دسکتاپ و Start Menu ساخته می‌شوند.
4. برای اجرای portable، پوشه‌ی `publish-folder` را همراه با پوشه‌ی `core` کنار `Manaray.exe` نگه دارید.

> دکمه‌ی بستن پنجره را به tray منتقل می‌کند و نوتیفیکیشن می‌دهد. برای خروج کامل، روی آیکون tray راست‌کلیک کنید و **Quit Manaray** را بزنید.

### استفاده

- **اتصال/قطع:** دکمه‌ی پاور یا کلید `Space`.
- **ایمپورت:** لینک‌های `vless://`، `vmess://`، `trojan://`، `ss://`، `hysteria2://`، `tuic://`، `wireguard://`، `socks5://` و `http://` را paste کنید یا URL اشتراک اضافه کنید. پارس لینک‌ها کاملاً محلی است.
- **سرورها:** جستجو، فیلتر گروه، مرتب‌سازی بر اساس ping، علاقه‌مندی، تست real-delay، کپی لینک و حذف.
- **مسیریابی:** انتخاب حالت Custom/Bypass LAN/Global، فعال/غیرفعال کردن presets، افزودن و حذف قوانین.
- **تنظیمات:** تم، پروکسی سیستم، TUN، پورت‌ها، auto-connect، auto-launch، start minimized، mux، fragment، sniffing، DNS، به‌روزرسانی خودکار اشتراک، backup/restore، لاگ هسته و نمایش مصرف منابع.
- **Tray:** راست‌کلیک برای Connect/Disconnect، باز کردن پنجره یا Quit.

### ساخت از سورس

نیازمندی: .NET 10 SDK روی ویندوز.

```powershell
cd src/Manaray
dotnet build -c Release
.\bin\Release\net10.0-windows\Manaray.exe
```

انتشار self-contained (بدون نیاز به نصب .NET روی سیستم مقصد):

```powershell
dotnet publish -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=false -p:PublishReadyToRun=true `
  -p:DebugType=none -p:DebugSymbols=false -o publish-folder
```

ساخت اینستالر (Inno Setup 6):

```powershell
winget install JRSoftware.InnoSetup
cd installer
iscc Manaray.iss
# خروجی: dist\Manaray-Windows-Setup-2.0.0.exe
```

### تست‌ها

```powershell
# تست کامل: پارس لینک، ساخت کانفیگ، اجرا/توقف هسته‌ها، gRPC/Clash traffic،
# subscription، VLESS/Hysteria2 e2e، backup/restore و migration
.\Manaray.exe --selftest
# گزارش: %TEMP%\manaray-selftest.txt

# اسکرین‌شات‌های UI با داده‌ی دمو
$env:MANARAY_DATA_DIR = "$env:TEMP\manaray-shots"
.\Manaray.exe --shots "$env:TEMP\manaray-shots-out"

# تست تعامل UI: تم، import، قوانین، log overlay، tray، minimize، close-to-tray
$env:MANARAY_DATA_DIR = "$env:TEMP\manaray-ui"
.\Manaray.exe --uitest "$env:TEMP\manaray-ui-out"

# اندازه‌گیری مصرف در حالت connected (autoConnect باید در state تست true باشد)
$env:MANARAY_DATA_DIR = "$env:TEMP\manaray-mem"
.\Manaray.exe --memtest "$env:TEMP\manaray-mem-out"
```

### داده‌ها و حریم خصوصی

- تنظیمات و سرورها در `%APPDATA%\Manaray\manaray.json` ذخیره می‌شوند.
- کانفیگ‌های نسخه‌ی ۱ به‌صورت خودکار migrate می‌شوند و قبل از تغییر، در `%APPDATA%\Manaray\backups\manaray-v1-backup-*.json` بکاپ گرفته می‌شود.
- متغیر `MANARAY_DATA_DIR` مسیر داده را override می‌کند (برای تست و اجرای portable).
- اطلاعات سرورها و لینک‌های اشتراک فقط روی دستگاه شما می‌مانند؛ اپ فقط با سرورها/اشتراک‌هایی که خودتان تنظیم می‌کنید ارتباط برقرار می‌کند.
- تغییرات پروکسی سیستم در `proxy-backup.json` بکاپ می‌شوند و هنگام قطع اتصال، خروج یا اجرای بعدی (در صورت قطع ناگهانی قبلی) بازگردانده می‌شوند.

### اجزای شخص ثالث

- **Xray-core** 26.12.22 — MPL-2.0 (`src/Manaray/Resources/Core/LICENSE.xray.txt`)
- **sing-box** 1.14.3 — GPL-3.0
- **Wintun** — `src/Manaray/Resources/Core/LICENSE.wintun.txt`
- **GeoIP / GeoSite** — لایسنس‌های upstream

خود Manaray یک اپ native .NET 10 WPF است؛ هسته‌های همراه به‌صورت پروسه‌های جداگانه اجرا می‌شوند و تغییری در آن‌ها داده نشده است.

</div>

---

## English

### Overview

**Manaray** is a native Windows desktop app built with .NET 10 WPF — no Electron, no WebView. It is a fixed, compact 450×800 window (no resize, no fullscreen) with macOS-style close/minimize buttons, day/night themes, and the exact Manaray green `#B4FFA4` on black. Pressing the close button minimizes the app to the system tray, shows a notification, and keeps the proxy running in the background.

### Features

- **Protocols:** VLESS (Reality, XHTTP, WS, gRPC, HTTPUpgrade, KCP, QUIC), VMess, Trojan, Shadowsocks, Hysteria2, TUIC, WireGuard, SOCKS5 and HTTP.
- **Two bundled cores:** Xray 26.12.22 for VLESS/VMess/Trojan/Shadowsocks/SOCKS/HTTP/TUN, and sing-box 1.14.3 for Hysteria2/TUIC/WireGuard/TUN. Cores start on demand and stop when disconnected.
- **Subscriptions:** import subscription URLs, parse base64/plain link lists, read `subscription-userinfo` usage/expiry headers, auto-update, and fetch directly or through a local/active proxy when direct access is blocked.
- **Routing:** custom rules for domain, domain suffix, keyword, regex, IP/CIDR, port, protocol and process with Proxy/Direct/Block actions; plus bypass-LAN, bypass-local-TLDs and block-ads presets. Modes: Custom, Bypass LAN, Global.
- **System integration:** system proxy with backup/restore of the previous Windows proxy settings, TUN mode with UAC elevation and relaunch, auto-launch, tray icon, close-to-tray with notification, and single-instance behavior.
- **Diagnostics:** real-delay test, ping-all, speed test, core config test, live traffic sparkline, session timer, core log, backup/restore, and a built-in self-test.
- **UI:** liquid-glass dark/light themes, smooth motion, Import/Add Rule/Log overlays, toast notifications, and a compact sidebar layout.
- **Installer:** `Manaray-Windows-Setup-2.0.0.exe` (Inno Setup) — per-user install with no admin required, desktop and Start Menu shortcuts, and an uninstaller.

### Performance

Measured on a Surface Laptop 3 (Core i5-1035G7, 16 GB RAM, Windows 11) with a local VLESS test server:

| State | CPU | Memory |
|---|---|---|
| Idle (window open) | **0%** | ~16 MB working set / ~63 MB private |
| Connected + polling | **~0.7–1.8%** | ~70–90 MB |
| Project target | <3% | <150 MB |

### Installation

1. Run `Manaray-Windows-Setup-2.0.0.exe` from Releases (or the `dist/` folder).
2. It installs per-user to `%LOCALAPPDATA%\Programs\Manaray`; no administrator rights are required.
3. Desktop and Start Menu shortcuts are created.
4. For a portable run, keep the `publish-folder` contents together with the `core` folder next to `Manaray.exe`.

> The close button hides the window to the system tray and shows a notification. To quit completely, right-click the tray icon and choose **Quit Manaray**.

### Usage

- **Connect / disconnect:** click the power button or press `Space`.
- **Import:** paste share links (`vless://`, `vmess://`, `trojan://`, `ss://`, `hysteria2://`, `tuic://`, `wireguard://`, `socks5://`, `http://`) or add a subscription URL. Links are parsed locally.
- **Servers:** search, filter by group, sort by ping, favorite, test real delay, copy share link, delete.
- **Routing:** choose Custom / Bypass LAN / Global, toggle presets, add or remove custom rules.
- **Settings:** theme, system proxy, TUN, ports, auto-connect, auto-launch, start minimized, mux, fragment, sniffing, DNS, subscription auto-update, backup/restore, core log, and performance readout.
- **Tray:** right-click for Connect/Disconnect, open the window, or Quit.

### Build from source

Requires the .NET 10 SDK on Windows.

```powershell
cd src/Manaray
dotnet build -c Release
.\bin\Release\net10.0-windows\Manaray.exe
```

Self-contained publish (no .NET runtime required on the target machine):

```powershell
dotnet publish -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=false -p:PublishReadyToRun=true `
  -p:DebugType=none -p:DebugSymbols=false -o publish-folder
```

Build the installer (Inno Setup 6):

```powershell
winget install JRSoftware.InnoSetup
cd installer
iscc Manaray.iss
# output: dist\Manaray-Windows-Setup-2.0.0.exe
```

### Test modes

```powershell
# Full self-test: link parsing, config generation, core start/stop,
# gRPC/Clash traffic, subscriptions, VLESS/Hysteria2 e2e, backup/restore and migration
.\Manaray.exe --selftest
# report: %TEMP%\manaray-selftest.txt

# UI screenshots with demo data
$env:MANARAY_DATA_DIR = "$env:TEMP\manaray-shots"
.\Manaray.exe --shots "$env:TEMP\manaray-shots-out"

# UI interaction test: theme, import, rules, log overlay, tray, minimize, close-to-tray
$env:MANARAY_DATA_DIR = "$env:TEMP\manaray-ui"
.\Manaray.exe --uitest "$env:TEMP\manaray-ui-out"

# Connected memory/CPU measurement (autoConnect must be enabled in the test state)
$env:MANARAY_DATA_DIR = "$env:TEMP\manaray-mem"
.\Manaray.exe --memtest "$env:TEMP\manaray-mem-out"
```

### Data and privacy

- App state is stored in `%APPDATA%\Manaray\manaray.json`.
- Legacy v1 configs are migrated automatically and backed up to `%APPDATA%\Manaray\backups\manaray-v1-backup-*.json` before any change.
- `MANARAY_DATA_DIR` overrides the data directory (used by tests and portable runs).
- Server credentials and subscription URLs stay on the device; the app only contacts the servers/subscriptions you configure.
- System proxy changes are backed up to `proxy-backup.json` and restored on disconnect, quit, or next launch if a previous run was interrupted.

### Repository layout

```
src/Manaray/
  App.xaml(.cs)          Application startup, single-instance, test modes
  MainWindow.xaml(.cs)   Window chrome, navigation, tray, overlays, animations
  Models/                Server, subscription, rule and settings models
  Services/              Link parser, Xray/sing-box config builders, core lifecycle,
                         subscriptions, system proxy, ping, store, theme
  ViewModels/            Main and overlay view models
  Views/                 Servers, Favorites, Subscriptions, Routing, Settings, overlays
  Controls/              ToggleSwitch, Sparkline, InputBox, SettingToggle
  Themes/                Dark/Light resource dictionaries and control styles
  Protos/                Stats gRPC contract and generated client sources
  Resources/Core/        Bundled xray.exe, sing-box.exe, wintun.dll, geo data, licenses
  SelfTest.cs            End-to-end self-test suite
installer/Manaray.iss    Inno Setup installer script
docs/screenshots/        Demo screenshots
```

### Third-party components

- **Xray-core** 26.12.22 — MPL-2.0 (`src/Manaray/Resources/Core/LICENSE.xray.txt`)
- **sing-box** 1.14.3 — GPL-3.0
- **Wintun** — see `src/Manaray/Resources/Core/LICENSE.wintun.txt`
- **GeoIP / GeoSite** data — upstream licenses

Manaray itself is a native .NET 10 WPF application; the bundled cores are launched as separate processes and are not modified.
