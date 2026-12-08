# 外设仪表台 / Peripheral Control Center

> 中文说明见 [README.zh-CN.md](README.zh-CN.md) · English below

**外设仪表台** (English: *Peripheral Control Center*) is a lightweight Windows desktop control
center for an **ASUS ROG gaming mouse** and a **Razer BlackShark V2 Pro** headset. It talks directly
to each device's HID interface — no Armoury Crate, no Razer Synapse, no drivers, no .NET SDK and no
third-party runtime.

> The in-app shell identifies itself as **"Peripheral Instrument // Control Deck"**; the executable
> is `PeripheralInstrument.exe`.

Windows 10/11 · .NET Framework 4.x (preinstalled) · single x86 exe · ~237 KB

> Unofficial community project. Not affiliated with, endorsed by, or supported by ASUSTeK or Razer.

## Screenshots

| Mouse page | Headset page |
| --- | --- |
| ![Mouse page](screenshot.png) | ![Headset page](screenshot-headset.png) |

## Introduction

The app manages two devices from a single window:

- **Mouse** — ASUS ROG Keris Wireless AimPoint 36K (`ROG 月刃 AimPoint 36K`). Connected over its
  2.4 GHz receiver (USB PID `0x1A68`) or Bluetooth (`0x1A66`); ASUS vendor id `0x0B05`.
- **Headset** — Razer BlackShark V2 Pro (2023) over its 2.4 GHz receiver
  (Razer VID `0x1532`, PID `0x0555`).

A persistent left device rail switches between the mouse and headset pages; the mouse uses a red
signal accent and the headset a green one.

## Features

### Mouse (read / write)

- **DPI management** — 4 onboard stages, 50-step adjustment, one-click presets
  (400 / 800 / 1600 / 2400 / 3200). Selecting a stage switches the mouse to it and writes it to firmware.
- **Polling rate** — 125 / 250 / 500 / 1000 Hz.
- **Debounce** — 4–32 ms (lower = faster response).
- **Angle snapping** — on / off.
- **Battery percentage** — on the mouse page and as the outer ring of the tray icon.
- **Instant apply** — every change is written to the mouse and saved to onboard firmware; there is
  no "Save" button.
- **Tray management** — dual-ring tray icon (outer red = mouse, inner green = headset), tooltip and a
  right-click menu with clickable device battery rows, "show window", "re-read both devices",
  "launch at logon" and "quit".
- **Launch at logon** — in-app switch and tray menu item, per-user `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`
  value, no admin rights; a logon start is silent (tray only) while a manual launch opens the window.

### Headset (read-only)

- **2.4 GHz receiver connection status** — whether the receiver is online and whether the headset answers.
- **Battery percentage** (0–100).
- **Charging-path status** — distinguishes "on battery" from "charging cable connected".
- The page reads once when selected and refreshes while visible, **releasing the shared HID handle
  after every transaction**, so Razer Synapse can stay open.
- No EQ, microphone, THX, lighting or firmware control is exposed.

### Device access policy

While the window is hidden, minimized, or a fullscreen app is in the foreground, the app **releases
the vendor HID handle and stops polling** so it never competes with the device for its own HID link.
A low-frequency keep-alive (~5 min) refreshes the tray rings; fullscreen detection runs about every
3 s without touching the device.

## Technology

- **Language / runtime** — C# on **.NET Framework 4.x** (written for C# 5 compatibility).
- **UI** — **WPF**, a single borderless window defined in `ui/MainWindow.xaml` and loaded from an
  embedded resource.
- **Device I/O** — direct **HID** access via **SetupAPI / hid.dll (`HidD_*`, `HidP_*`) / kernel32
  (`CreateFile`, `ReadFile`, `WriteFile`)** P/Invoke. The ASUS mouse uses its private HID protocol;
  the Razer headset uses a 64-byte "PA" exchange.
- **Packaging** — the in-box `csc.exe` compiles everything into a single **x86** `.exe` with the
  XAML, multi-size icon and DPI manifest embedded. No NuGet, SDK or Visual Studio required.

## Requirements

- Windows 10 (tested on x64) or Windows 11 (untested); the app itself is compiled x86.
- .NET Framework 4.5 or later (Windows 10/11 ship with 4.8).
- ASUS ROG mouse connected via its 2.4 GHz USB receiver (PID `0x1A68`) or Bluetooth (`0x1A66`).
- Razer BlackShark V2 Pro (2023) connected via its 2.4 GHz USB receiver (`1532:0555`).
- No administrator rights are required for normal use or for launch-at-logon.

## Compatibility and testing

| Device / OS | Status |
| --- | --- |
| ASUS ROG Keris Wireless AimPoint 36K (USB `0x1A68` / BT `0x1A66`) | **Tested** on physical hardware |
| Razer BlackShark V2 Pro (2023) (USB `1532:0555`) | **Tested** — read-only paths only |
| Other ROG mice sharing the ASUS private HID protocol | **Untested** — DPI / polling / debounce writes are model-specific |
| Other Razer headsets | **Untested** — the 64-byte "PA" exchange is model-specific |
| Windows 10 (x64, x86 build) | **Tested** |
| Windows 11 | Untested — same .NET 4.8 / HID stack, expected to work |

> No prebuilt binary is published on purpose. Firmware writes are model-specific and, in the worst
> case, irreversible. Build from source and start with `--no-device` (UI-only) if your hardware
> differs from the two devices above.

## Build and run

```powershell
# from the repository root
.\build\build.ps1                        # -> dist\PeripheralInstrument.exe
.\build\build.ps1 -Out C:\tmp\test.exe   # custom output path
```

Then run `dist\PeripheralInstrument.exe`. Windows SmartScreen may warn because the exe is not
code-signed; choose "More info" → "Run anyway", or build it yourself.

Notes:

- The .NET Framework `csc.exe` only supports **C# 5** (no `out var`, string interpolation or `?.`).
- `System.Drawing` / `System.Windows.Forms` are pulled in automatically; do not reference them
  explicitly (a duplicate reference yields `error CS1703`).

### Diagnostic switches

| Switch | Effect |
| --- | --- |
| `--no-poll` | Keep tray and window but stop periodic device polling |
| `--no-device` | Never open the vendor HID collection (UI-only check) |
| `--shot <png>` | Render the window offscreen to a PNG and exit |
| `--shot-live <png>` | Same, after pulling live state from the device |
| `--shot-headset <png>` | Like `--shot-live`, on the headset page |
| `--icon <png>` | Export the tray icons as a strip |

## Project structure

```
control-center/
├─ build/
│  ├─ build.ps1                 build script (in-box csc.exe -> single x86 exe)
│  └─ test.ps1                  host-side headset test harness build
├─ src/                         C# sources (C# 5 / .NET Framework 4.x)
│  ├─ App.cs                    entry point, single instance, DPI, offscreen renderer
│  ├─ MainController.cs         UI binding, polling, suspend policy, headset page state
│  ├─ NativeMethods.cs          SetupAPI / HID / kernel32 P/Invoke
│  ├─ Connection.cs             transport detection (2.4 GHz / Bluetooth / wired)
│  ├─ AsusHidDevice.cs          ASUS mouse enumeration + synchronous HID I/O
│  ├─ AsusProtocol.cs           ASUS command encoding / state parsing
│  ├─ AutoStart.cs              HKCU Run key read/write
│  ├─ TrayIcon.cs               tray icon, dual battery ring, context menu, diagnostics
│  ├─ WindowFit.cs              window sizing / fitting
│  ├─ RazerHidDevice.cs         Razer HID enumeration + PA exchange
│  ├─ RazerBlackSharkProtocol.cs BlackShark frame parsing
│  ├─ HeadsetService.cs         headset read service
│  ├─ HeadsetController.cs      headset page controller
│  ├─ HeadsetPageState.cs       headset page view state
│  └─ HeadsetTransactionPlan.cs bounded read retry plan
├─ ui/
│  ├─ MainWindow.xaml           borderless WPF shell ("Control Deck")
│  ├─ app.ico                   multi-size program icon
│  ├─ app.manifest              DPI-awareness declaration
│  └─ hero.png, icon-source.svg, icon-small-source.svg   icon assets
├─ tests/
│  ├─ HeadsetProtocolTests.cs   protocol parser tests
│  ├─ HeadsetServiceTests.cs    service / retry tests
│  ├─ HeadsetProbe.cs           live probe
│  └─ HeadsetTests.csproj
├─ docs/superpowers/            design and implementation notes (plans, specs)
├─ design-previews/             UI exploration previews (tactical / industrial)
├─ screenshot.png               mouse page
├─ screenshot-headset.png       headset page
├─ tray-icons.png               tray icon strip
├─ README.md, README.zh-CN.md
├─ CHANGELOG.md, DESIGN.md, UX-CONTRACT.md, HANDOFF.md
└─ DISCLAIMER.md, CONTRIBUTING.md, LICENSE
```

## Disclaimer

This is an **unofficial** project. It is **not affiliated with, endorsed by, or supported by**
ASUSTeK Computer Inc. or Razer Inc. "ROG", "Armoury Crate", "Razer", "BlackShark" and "Synapse" are
trademarks of their respective owners and are used here only to describe compatibility.

The tool communicates with the mouse over a **private, undocumented HID protocol** and writes
settings into its **onboard firmware**. Commands were verified on one model (ROG Keris Wireless
AimPoint 36K); other models may share the protocol but are untested. The software is provided
"as is", without warranty of any kind. You use it at your own risk; the authors are not liable for
hardware damage, data loss, or voided warranty. Keep Armoury Crate (or a settings backup) if you want
a way back to vendor defaults. Use `--no-device` first if you want to inspect the UI without any
device access.

## License

[MIT](LICENSE). Not affiliated with ASUSTeK or Razer.
