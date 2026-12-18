<h1 align="center">
  <img src="https://octotap.ddxoyy.info/asset/images/icon.png" width="96" alt="Octotap"><br>
  Octotap
</h1>

<p align="center"><b>A clipboard manager that stays out of the way.</b></p>

<p align="center">Double-tap <kbd>Ctrl</kbd>, pick a record, paste.<br>
Text, images and files, all in one place.</p>

<p align="center">
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?logo=windows&logoColor=white">
  <img alt="64-bit only" src="https://img.shields.io/badge/x64-64--bit-555555">
  <img alt="Data stays local" src="https://img.shields.io/badge/data-stays%20local-2F855A">
  <img alt="Closed source" src="https://img.shields.io/badge/source-closed-888888">
</p>

---

<img src="https://octotap.ddxoyy.info/asset/images/theme-glow.png" alt="Octotap main window — Glow theme, light mode" width="100%">

<p align="center"><sub>Glow theme</sub></p>

---

## What it is

Octotap lives in the system tray and records everything you copy — plain text, formatted text, images, files. Press the hotkey and a compact window appears where your cursor is; the record you want is a few keystrokes away, and pasting puts it back into whichever app you came from.

No accounts, no cloud, no sync service. A single SQLite file on your own disk holds your history, and everything works with the network unplugged.

## Features

- **Every clipboard format** — text, rich text, images and file lists are all captured. Duplicates collapse into one record, and the things you use most float back to the top.
- **Instant search** — `/` focuses the search box; matches are highlighted as you type and the list filters on every keystroke. Multiple keywords narrow the result set together.
- **Image text is searchable** — a screenshot is more than pixels: the text inside it is recognised on your machine and indexed, so searching for a word from a screenshot finds that image.
- **Clothesline** — for the handful of snippets you reach for all day, hang them on a rope along the top edge of your screen. Hover the edge to pull it down, click to paste, drag to reorder. One rope per monitor, and its style and behaviour are set independently.
- **Favorites and remarks** — star the records you keep coming back to and they get a tab of their own; attach a remark so you remember why you saved it.
- **Pinnable preview** — <kbd>V</kbd> opens a real preview: the full image, the whole file list, the original text. The preview is its own window, so it never steals focus, and you can pin it to keep it open while you work.
- **Multi-monitor and mixed DPI** — the window opens on the monitor your cursor is on and lands at the right size on 4K, scaled and mixed-DPI setups.
- **Four themes** — Glow, Modern, Classic and Minimal, each with a light and a dark variant, or follow the system setting. Interface available in English and Simplified Chinese.

## Download

Get the latest build from the [**Releases**](../../releases/latest) page of this repository, or from the official download page:

- Releases and changelog: <https://octotap.ddxoyy.info/release.html>
- Website: <https://octotap.ddxoyy.info>

## Install

1. Download `Octotap-<version>-windows-amd64.zip`.
2. Unzip it anywhere you like — a folder under `%LocalAppData%` is a common choice.
3. Run `Octotap.exe`. No installer, no administrator rights.

The app is portable in the sense that the executable can sit anywhere; your history, settings and the clothesline layout live in `%AppData%\Octotap`, which is separate from the program folder.

**Upgrading** — quit Octotap from the tray, replace `Octotap.exe` with the new one, start it again. Your data is untouched. You can also check for a newer build from the tray menu (**Check Update**) or **Settings → About → Check for updates**; Octotap downloads the package, verifies it and restarts into it.

## System requirements

| | |
|---|---|
| OS | Windows 10 version 1809 (October 2018) or newer; all Windows 11 versions |
| Architecture | 64-bit (x64) |
| Disk | 100 MB free |
| Runtime | WebView2 — preinstalled on Windows 11, normally installed automatically on Windows 10 |

## Keyboard

Octotap is built to be driven without the mouse.

| Keys | Action |
|---|---|
| Double-tap <kbd>Ctrl</kbd> | Open the main window from any app |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> | Alternative global hotkey (both are configurable) |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Move through records |
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | Switch tabs |
| <kbd>1</kbd>–<kbd>5</kbd> | Jump to All / Text / Image / File / Favorites |
| <kbd>gg</kbd> | Jump to the first record |
| <kbd>/</kbd> | Focus the search box |
| <kbd>Ctrl</kbd> + <kbd>U</kbd> | Clear the search |
| <kbd>V</kbd> | Open the preview window |
| <kbd>Enter</kbd> | Paste the selected record |
| <kbd>S</kbd> | Add to / remove from favorites |
| <kbd>R</kbd> | Edit the remark |
| <kbd>D</kbd> | Delete (asks for confirmation) |
| <kbd>T</kbd> | Toggle the window's always-on-top |
| <kbd>O</kbd> | Open settings |
| <kbd>Esc</kbd> | Leave search / close the window |

In the preview window:

| Keys | Action |
|---|---|
| <kbd>Esc</kbd> | Close the preview |
| <kbd>T</kbd> | Pin it so it stays open |
| <kbd>A</kbd> | Resize to fit the content |
| <kbd>Ctrl</kbd> + mouse wheel | Zoom, 0.25× to 4× |
| <kbd>Ctrl</kbd> + <kbd>0</kbd> | Reset zoom to 100% |

## Privacy

- Everything is stored locally in `%AppData%\Octotap`. Nothing is uploaded, and there is no account to create.
- Text recognition for images runs on your machine — screenshots are never sent anywhere.
- The only network request Octotap makes is the update check, and it only happens when you ask for it. Nothing else leaves the machine.
- Clipboard contents are saved as you copy them, including anything sensitive you copy. Passwords, tokens and keys pasted into forms will end up in your history — clear the history, or avoid copying them while Octotap is running.

## About this repository

This repository is the **release channel and the issue tracker only**. The source code is not published: Octotap is a closed-source application, free for personal use, and this repository intentionally contains no code.

Bug reports, feature requests and questions are genuinely useful and go into how the app is built next. Access to the source cannot be granted — that is simply how the product is distributed.

## Reporting an issue

Please include:

- The version — **Settings → About** shows it; paste the whole string, including the `+…` part.
- Your Windows version and whether the monitor setup is scaled or mixed-DPI.
- What you did, what you expected, what happened instead. A screenshot helps a lot.
- Whether the problem started after an update.

Your anti-virus flags the download? Octotap ships as a single unsigned executable, so heuristic scanners occasionally misjudge it. Compare the `SHA-256` published on the official release page with the file you downloaded; if they match, allowlist the executable.

## Links

- Website — <https://octotap.ddxoyy.info>
- Manual — <https://octotap.ddxoyy.info/docs.html>
- Releases and changelog — <https://octotap.ddxoyy.info/release.html>

<sub>Octotap is proprietary software. © 2026 Hattiss. Personal use only; no edits or commercial use. Source code is not published.</sub>
