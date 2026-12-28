<p align="center">
  <img src="assets/logo.png" alt="Veyl logo" width="132">
</p>

<h1 align="center">Veyl</h1>

<p align="center">A light web browser for Windows, written from scratch in Rust.</p>

<p align="center">
  <a href="https://github.com/PourquoiPasMoi/veyl-browser/releases/latest"><b>Download Veyl for Windows</b></a>
</p>

<p align="center">Windows 10 and 11 &nbsp;·&nbsp; about 5.5 MB installer</p>

<!--
  SCREENSHOT 1: main window. Save it as assets/screenshot-browser.png and remove these comment marks.
<p align="center">
  <img src="assets/screenshot-browser.png" alt="The Veyl window with a page open" width="860">
</p>
-->

## Why Veyl

The window, tabs, address bar and menus are drawn by Veyl's own code. There is no Electron and no bundled copy of Chromium, which is why the installer is small. Web pages are displayed by WebView2, the Microsoft engine that Windows already provides, so Veyl does not have a page engine of its own.

The things you would usually add with extensions or extra programs, such as ad blocking, a password manager and a download manager, are built in.

## Features

| Feature | What it does |
|---|---|
| **Ad and tracker blocking** | Built in and on by default, with a switch for each site. Popups are blocked too. |
| **Memory Saver** | Puts inactive tabs to sleep and wakes them when you return. In one measurement, three tabs of about 80 MB each went from 539 MB to 237 MB in total. |
| **Passwords** | A vault encrypted with your Windows account, with autofill and CSV import and export. Windows Hello confirms it is you before a password is shown, copied or exported. |
| **Bookmarks** | Add or remove a page with the star in the address bar. |
| **Moving in** | Imports bookmarks, history and quick links from Chrome, Edge, Brave and Firefox. |
| **Private sites** | Mark a site as private and it opens in a private session that is left out of your history. |
| **Session restore** | Can reopen your tabs the next time you start. |
| **Updates** | Veyl updates itself. |

### Downloads

| Downloads | What you get |
|---|---|
| **Faster transfers** | Files are split into segments and fetched over several connections. |
| **Control** | Pause and resume, a queue, speed limits, a scheduler and checksum verification. |
| **Video** | A Download button on video players with a quality menu. HLS and DASH streams can be saved. |
| **Torrents** | Magnet links and .torrent files open directly in the browser. |

Please download only what you have the right to download.

<!--
  SCREENSHOT 2: downloads page. Save it as assets/screenshot-downloads.png and remove these comment marks.
<p align="center">
  <img src="assets/screenshot-downloads.png" alt="The Veyl downloads page" width="860">
</p>
-->

## Requirements

- Windows 10 or 11, 64-bit
- Microsoft Edge WebView2 Runtime. Windows 11 already has it. On Windows 10 it is usually present, and if not it is a [free download from Microsoft](https://go.microsoft.com/fwlink/p/?LinkId=2124703).

## Install

1. Download `VeylSetup.exe` from the [latest release](https://github.com/PourquoiPasMoi/veyl-browser/releases/latest).
2. Open it. Windows SmartScreen may show a blue box because the installer is not code-signed. Choose **More info**, then **Run anyway**.
3. Press **Install**, then **Launch Veyl**. No administrator rights are needed. Later you find it in the Start menu.

To remove it, uninstall Veyl from the Windows list of installed apps. You can choose to remove your browsing data at the same time.

## Updates

Veyl updates itself. New versions are published on the [releases page](https://github.com/PourquoiPasMoi/veyl-browser/releases) of this repository.

## Privacy

Veyl has no telemetry, no account and no sync service. Your history, bookmarks, settings and passwords are stored on your PC.

Apart from the pages you open, this is what goes over the network:

| What | When | How to stop it |
|---|---|---|
| Filter lists from `easylist.to` | When the saved copy is more than a few days old | |
| Search suggestions from your search engine (DuckDuckGo by default) | While you type words in the address bar | Turn off search suggestions in Settings |
| Update check against this repository on GitHub | To find new versions | |
| Torrent traffic, including peers and trackers. Your IP address is visible to them | Only while a torrent is running | Pause or remove the torrent |

Two things to know about the page engine. WebView2 is a Microsoft component with its own data handling, covered by Microsoft's privacy terms. Veyl turns off its SmartScreen check, so it will not warn you about known dangerous sites.

## FAQ

**Is Veyl based on Chromium?**
The interface is not. Pages are rendered by WebView2, which is Chromium-based and part of Windows.

**Can I use Chrome extensions?**
No. Ad blocking, passwords and downloads are built in.

**Is it available for macOS or Linux?**
No, only Windows.

**Is the source code here?**
No. This repository holds the description of Veyl and its releases.

**Where do I report a problem?**
Open an [issue](https://github.com/PourquoiPasMoi/veyl-browser/issues).
