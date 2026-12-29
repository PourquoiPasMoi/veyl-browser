<p align="center">
  <img src="assets/logo.png" alt="Veyl logo" width="132">
</p>

<h1 align="center">Veyl</h1>

<p align="center">A light web browser for Windows, written from scratch in Rust.</p>

<p align="center">
  <a href="https://github.com/PourquoiPasMoi/veyl-browser/releases/latest"><b>Download Veyl for Windows</b></a>
</p>

<p align="center">Windows 10 and 11 &nbsp;·&nbsp; about 6.5 MB installer</p>

<p align="center">
  <img src="assets/screenshot-browser.png" alt="The Veyl window showing the new tab page" width="860">
</p>

## Why Veyl

The window, tabs, address bar and menus are drawn by Veyl's own code. There is no Electron and no bundled copy of Chromium, which is why the installer is small. Web pages are displayed by WebView2, the Microsoft engine that Windows already provides, so Veyl does not have a page engine of its own.

The things you would usually add with extensions or extra programs, such as ad blocking, a password manager and a download manager, are built in.

## Features

| Feature | What it does |
|---|---|
| **Tabs** | Each tab shows the logo of its site, and Veyl's own pages have icons in your profile's accent colour. Sleeping tabs are greyed. When many are open they shrink to their icons, then the strip scrolls. |
| **Animations** | A short one when you open a new tab, and the page slides in when you move to another tab. Each can be turned off in Settings, Tabs, and both are off when Windows animations are off. |
| **Ad and tracker blocking** | Built in and on by default, with a switch for each site. Popups are blocked too. |
| **Memory Saver** | Puts inactive tabs to sleep and wakes them when you return, with Back and Forward as you left them. In one measurement, three tabs of about 80 MB each went from 539 MB to 237 MB in total. |
| **Site rules** | Right-click a tab to choose when that site may sleep, or that it never does. |
| **Start page shortcuts** | Show them as names or as one-colour site icons, and drag them into order. |
| **Prompts** | Permissions, sign-in boxes, certificate warnings, page messages, the right-click menu and find on page are Veyl's own. Your site permissions are listed in Settings. |
| **Passwords** | A vault encrypted with your Windows account, with autofill and CSV import and export. Windows Hello confirms it is you before a password is shown, copied or exported. |
| **Bookmarks** | Add or remove a page with the star in the address bar. |
| **Moving in** | Imports bookmarks, history and quick links from Chrome, Edge, Brave and Firefox. |
| **Private sites** | Mark a site as private and it opens in a private session that is left out of your history. |
| **Session restore** | Can reopen your tabs the next time you start. |
| **Profiles** | Separate profiles, each with its own history, cookies, settings and open tabs. Choose a name, avatar and accent colour for each. |
| **Achievements** | 40 achievements. Some unlock frames, banners, colours and titles for your profile. Counted and kept only on your PC, and you can switch them off. |
| **Settings** | One page with search, including keyboard shortcuts you can change. |
| **AI agent control** | Programs that speak MCP can work in Veyl, in tabs you can see or in hidden ones. Off until you turn it on. [More below](#ai-agent-control-mcp). |
| **Updates** | Veyl updates itself. |

### Downloads

| Downloads | What you get |
|---|---|
| **Faster transfers** | Files are split into segments and fetched over several connections. |
| **Control** | Pause and resume, a queue, speed limits, a scheduler and checksum verification. |
| **Video** | A Download button on video players with a quality menu. HLS and DASH streams can be saved. |
| **Torrents** | Magnet links and .torrent files open directly in the browser. |
| **Shortcut** | Ctrl+J opens the downloads page. |
| **Toolbar button** | Shows progress and opens a panel with your latest downloads. |
| **Drag out** | Drag finished downloads to the desktop, a folder, an e-mail or an upload area. |
| **Several at once** | Pick several downloads to drag, resume, stop or delete them together. |

Please download only what you have the right to download.

<p align="center">
  <img src="assets/screenshot-downloads.png" alt="The Veyl downloads page" width="860">
</p>

### AI agent control (MCP)

Veyl has an MCP server built in. An AI agent that speaks MCP can open pages, read them, click, type and take pictures directly in Veyl.

1. In Settings, AI agents, turn on **Let AI agents use Veyl**.
2. Press **Copy setup command** and run it once in a terminal. For Claude Code it looks like this, with your own user name in the path:

```
claude mcp add --scope user veyl -- "C:\Users\YOU\AppData\Local\Programs\Veyl\veyl.exe" --mcp
```

Other MCP programs start `veyl.exe` with the argument `--mcp`. Add `--headless` to let the agent work in hidden tabs, or `--agent-profile` for hidden tabs in an empty profile without your logins.

| Agents | What applies |
|---|---|
| **Tabs** | An agent uses only the tabs it opens and the ones you hand over with a right click. They are marked and have a Stop button. |
| **Your logins** | Agents work with the sites you are signed in to, unless they use the empty profile. |
| **Saved passwords** | Agents cannot read them. If you allow it, an agent can ask Veyl to sign in with a saved login. Veyl asks you every time and fills it in itself. |
| **JavaScript** | Agents can run scripts in the pages they work in and read what the page's own scripts can, including cookies that are not marked HttpOnly. You can turn this off. |
| **Off limits** | Veyl's settings, its password page and its other pages. |

What an agent reads in a page goes to the program that runs it, so turn this on only for programs you trust.

## Requirements

- Windows 10 or 11, 64-bit
- Microsoft Edge WebView2 Runtime. Windows 11 already has it. On Windows 10 it is usually present, and if not it is a [free download from Microsoft](https://go.microsoft.com/fwlink/p/?LinkId=2124703).

## Install

1. Download `VeylSetup.exe` from the [latest release](https://github.com/PourquoiPasMoi/veyl-browser/releases/latest).
2. Open it. Windows SmartScreen may show a blue box because the installer is not code-signed. Choose **More info**, then **Run anyway**.
3. Press **Install**, then **Launch Veyl**. No administrator rights are needed. Later you find it in the Start menu.

To remove it, uninstall Veyl from the Windows list of installed apps. You can choose to remove your browsing data at the same time.

## Updates

Veyl updates itself. It looks for a new version shortly after it starts and then every six hours, checks its signature, downloads it and installs it the next time it starts.

You can turn automatic updating off in Settings, About. Veyl then still checks and tells you about a new version, but downloads nothing until you press **Update**.

New versions are published on the [releases page](https://github.com/PourquoiPasMoi/veyl-browser/releases) of this repository. Version 0.13.0 and older cannot update themselves: download and run the latest installer once. Your data stays.

## Privacy

Veyl has no telemetry, no account and no sync service. Your history, bookmarks, settings, passwords and achievements are stored on your PC. Nothing from private sites or tabs is counted towards achievements.

Apart from the pages you open, this is what goes over the network:

| What | When | How to stop it |
|---|---|---|
| Filter lists from `easylist.to` | Only while the ad blocker is on, when there is no saved copy or it is more than four days old, or when you press Update now | Turn off ad blocking |
| Search suggestions from your search engine (DuckDuckGo by default) | While you type words in the address bar. Not for web addresses or your private sites | Turn off search suggestions in Settings |
| Update check against this repository on GitHub | Shortly after start and every six hours, even when automatic updating is off | |
| Torrent traffic, including peers and trackers. Your IP address is visible to them | Only while a torrent is running | Pause or remove the torrent |

Two things to know about the page engine. WebView2 is a Microsoft component with its own data handling, covered by Microsoft's privacy terms. Its SmartScreen check is off unless you turn it on, so by default Veyl will not warn you about known dangerous sites.

You can turn it on in Settings, Privacy. Microsoft then checks the pages you open, and files the web view downloads itself, against its list of harmful ones, which sends their addresses to Microsoft, private sites included. Files fetched by Veyl's download manager are not checked. The setting applies to all profiles, and turning it on takes effect after a restart.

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
