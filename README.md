<div align="center">

**English** | [Tiếng Việt](README.vi.md)

<img src="icon.png" width="96" alt="UniZone icon">

# UniZone

**Put any window in the right place with one shortcut, or straight from its Maximize button.**<br>
**Written in Rust: ultra-light, ultra-fast.** Free, no installation needed.

![Version](https://img.shields.io/badge/version-0.1.1-1E88E5)
![Language: Rust](https://img.shields.io/badge/Language-Rust-CE412B?logo=rust)
[![License: Freeware](https://img.shields.io/badge/License-Freeware-2E7D32)](LICENSE)
![Windows](https://img.shields.io/badge/Windows-10_%7C_11-0078D4)
![macOS](https://img.shields.io/badge/macOS-beta-555555)

[Download](#download) · [How to use](#how-to-use) · [Shortcuts](#default-shortcuts) · [FAQ](#faq)

<img src="gioi-thieu.png" alt="Point at the Maximize button, pick a zone, and the window moves there">

</div>

## Ultra-light and ultra-fast, thanks to Rust

UniZone is written entirely in **Rust** and runs directly on your computer, with no bundled browser or heavy framework. It makes no network connections and collects no data.

| | |
|---|---|
| **Ultra-light** | The Windows app is a single **0.15 MB** file, and the download is only about 0.1 MB |
| **Ultra-fast** | Press a shortcut and the window is in place in about **0.01 seconds** |

<sub>Measured on a Windows 10 computer.</sub>

## Download

| System | File | Size |
|---|---|---|
| **Windows** 10, 11 (64-bit) | [**UniZone.zip**](https://github.com/ntycle/UniZone/releases/latest/download/UniZone.zip) | 0.1 MB |
| **macOS** 11 or later, Apple Silicon and Intel *(beta)* | [**UniZone-macOS.dmg**](https://github.com/ntycle/UniZone/releases/latest/download/UniZone-macOS.dmg) | 0.6 MB |

The macOS version is in beta. If something goes wrong, please report it in [Issues](https://github.com/ntycle/UniZone/issues).

## How to use

1. **Open the app.** On Windows, unzip the download and open `UniZone.exe`. On macOS, open the `.dmg` file, drag `UniZone` to **Applications**, then see [First launch on macOS](#first-launch-on-macos).
2. **Use the keyboard.** Click a window, then press `Alt+1` to `Alt+6` (macOS: `Ctrl+Option+1` to `6`).
3. **Use the mouse.** Point at the Maximize button (macOS: the green button) and a small panel appears right away. Hover over a zone to preview it, click to move the window there.

### Default shortcuts

| Windows | macOS | Position |
|---|---|---|
| `Alt+1` | `Ctrl+Option+1` | Left half |
| `Alt+2` | `Ctrl+Option+2` | Right half |
| `Alt+3` | `Ctrl+Option+3` | Top right corner |
| `Alt+4` | `Ctrl+Option+4` | Bottom right corner |
| `Alt+5` | `Ctrl+Option+5` | Top left corner |
| `Alt+6` | `Ctrl+Option+6` | Bottom left corner |

### Draw your own zones

<img src="cai-dat.png" width="560" alt="UniZone settings window">

Open the settings from the tray icon (macOS: the menu bar icon), choose a monitor, then drag the zones the way you like. A translucent frame on the screen shows the real position and size. Hold `Shift` for fine adjustments. Click **Save** when you are done; all other settings take effect immediately.

<a id="mở-lần-đầu-trên-macos"></a>

### First launch on macOS

macOS blocks apps that are not registered with Apple, and asks for permission before an app can move windows. You only need to do this once:

1. Open `UniZone` in the **Applications** folder. When macOS blocks it, click **Done**.
2. Open **System Settings > Privacy & Security**, scroll down and click **Open Anyway**.
3. In the UniZone window, click **Open permission page…**, then turn on UniZone in the **Accessibility** list.

## Features

- **System-wide shortcuts** for every zone, which you can change
- **Zone panel on the Maximize button**, in three sizes, or turned off completely
- **Multiple monitors:** press a shortcut and the window goes to the monitor where you drew that zone
- **Visual zone editor:** drag and drop, snapping edges, live preview on the real screen
- **Keep the taskbar clear** or use the full screen
- **Turn shortcuts off** if you only want the mouse, and the keys go back to your other apps
- **Start with your computer** and stay in the system tray or menu bar
- **Light and dark appearance** that follows your system

The app is in English. The `HUONG-DAN.txt` guide included in each download is in Vietnamese.

## FAQ

<details>
<summary><b>Windows shows a SmartScreen warning?</b></summary>
<br>

The app is not digitally signed yet, so Windows may show a warning the first time you open it. Only run files downloaded from this page.
</details>

<details>
<summary><b>I press a shortcut but the window does not move?</b></summary>
<br>

- The window is running as administrator: run UniZone as administrator too.
- Another app is already using the shortcut: choose a different one in the settings.
- macOS: check that UniZone is turned on under **Accessibility**, and that the window is not in full screen mode.
</details>

<details>
<summary><b>Alt+1 no longer works in another app?</b></summary>
<br>

Other apps do not receive shortcuts that are assigned to UniZone. Choose a different shortcut, or turn off **Keyboard shortcuts** to use only the mouse.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>
<br>

- **Windows:** turn off "Start with Windows" if it is on, exit the app, then delete its folder and `%APPDATA%\UniZone`.
- **macOS:** turn off "Start at login" if it is on, quit UniZone from the menu bar, then delete the app and `~/Library/Application Support/UniZone`.
</details>

## What's new

**0.1.1** (January 1, 2027)

- Windows: the zone panel also appears on the full-screen Remote Desktop bar when you point at the square button in the middle
- Windows: the title bar shows the version number
- The Windows app is 26% smaller: 148 KB, down from 200 KB
- Windows: the preview frame is drawn about 2 times faster while you drag a zone
- The macOS app is slightly smaller

**0.1.0** (January 1, 2027)

- First version for Windows, and a beta for macOS

## License

UniZone is freeware, for both personal and commercial use. You may share it unmodified, but you may not sell, modify or rename it. See [LICENSE](LICENSE) and [third-party components](THIRD-PARTY.txt).

---

<div align="center">

Sponsored by [quanlytro.net](https://quanlytro.net) - Free Rental Room Management

</div>
