<p align="center">
  <a href="https://eye-dm.github.io"><img src=".github/assets/banner.png" alt="eye-dm: the fast, reliable download manager for Mac and Windows" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/eye-dm/releases/releases/latest"><img src="https://img.shields.io/github/v/release/eye-dm/releases?label=latest%20version&color=1f56d8" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/macOS-Apple%20silicon%20%7C%20Intel-111827?logo=apple&logoColor=white" alt="macOS: Apple silicon and Intel">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4" alt="Windows 10 and 11">
  <a href="https://eye-dm.github.io/#youtube"><img src="https://img.shields.io/badge/works%20with-YouTube-FF0000?logo=youtube&logoColor=white" alt="Works with YouTube"></a>
</p>

<p align="center">
  <a href="https://eye-dm.github.io"><b>Website</b></a> ·
  <a href="https://github.com/eye-dm/releases/releases/latest"><b>Download</b></a> ·
  <a href="https://eye-dm.github.io/#questions"><b>FAQ</b></a> ·
  <a href="https://github.com/eye-dm/releases/issues"><b>Report a Bug</b></a> ·
  <a href="https://eye-dm.github.io/privacy"><b>Privacy</b></a>
</p>

---

**eye-dm** is a download manager for Mac and Windows. It downloads each file over several connections at once, picks up where it stopped after lost Wi-Fi or a restart, takes over downloads from your browser, and saves YouTube videos in the quality you choose. If you've used Internet Download Manager on Windows, it will feel familiar, and it runs natively on Mac too.

This repository hosts eye-dm's **installers, release notes and issue tracker**. The app's source code is private for now.

## Download

| Your computer | Installer |
| --- | --- |
| Mac with Apple silicon (M1 and later) | `eye-dm_<version>_aarch64.dmg` |
| Intel Mac | `eye-dm_<version>_x64.dmg` |
| Windows 10 / 11 (64-bit) | `eye-dm_<version>_x64-setup.exe` (or the `.msi`) |

Get them from the **[latest release](https://github.com/eye-dm/releases/releases/latest)**, or let **[eye-dm.github.io](https://eye-dm.github.io)** pick the right one for your computer. See what changed in each version in the **[changelog](CHANGELOG.md)**.

Not sure which Mac you have? Open the Apple menu › **About This Mac**: "Chip: Apple M…" means Apple silicon, "Processor: … Intel" means Intel.

> [!NOTE]
> eye-dm isn't code-signed yet, so your system will warn you the first time you open it.
> **Mac:** right-click eye-dm in Applications and choose **Open**. **Windows:** if SmartScreen appears, choose **More info › Run anyway**.

Once installed, eye-dm updates itself: it checks for a new version when it starts and every few hours, and asks before installing. Every update is signed and verified before it installs.

## Features

<p align="center">
  <img src=".github/assets/screenshot-main.png" alt="The eye-dm main window: downloads sorted into categories, with queues and a status bar" width="88%">
</p>

- **Faster downloads.** Each file is split into parts that download at the same time, over up to 32 connections. When a part finishes early, its connection helps the slowest one.
- **Resume after anything.** Lost Wi-Fi, sleep, a restart or a crash: eye-dm keeps what it has and continues. If a link expires halfway, give it a fresh one with **Refresh Download Address** and it carries on.
- **YouTube and other video sites.** Pick any quality the video offers, up to 4K and 60 fps, or audio only (M4A). The picture and sound are saved together as one MP4. The video engine ([yt-dlp](https://github.com/yt-dlp/yt-dlp)) updates itself daily, so downloads keep working when sites change.
- **Streaming video.** HLS (`.m3u8`) and DASH (`.mpd`) streams are saved as a single file.
- **Works with your browser.** The included extension for Chrome, Edge, Brave, Vivaldi, Chromium and Firefox hands downloads to eye-dm with their cookies, so files behind a login download too. You can also drag a link onto the eye-dm window.
- **Queues and Scheduler.** Run big downloads overnight, choose how many files download at once, set a download limit for metered connections, and quit or shut down the computer when the queue is done.
- **Site Grabber.** Point it at a page, choose file types and how deep to look, and it adds every matching file to a queue.
- **Organized.** Downloads are sorted by type (Compressed, Documents, Music, Programs, Video), each into its own folder.
- **Private.** No account, no ads, no analytics.

<p align="center">
  <img src=".github/assets/screenshot-progress.png" alt="An eye-dm download in progress over 8 connections" width="88%">
</p>

## Getting Started

1. **Install** eye-dm from the [latest release](https://github.com/eye-dm/releases/releases/latest).
2. **Connect your browser.** eye-dm opens its **Browsers** window on first launch and shows how to turn on the extension in each browser you use.
3. **Download as usual.** Click a download link, or a video's **Download Video** button. You can also choose **Add URL** in eye-dm and paste a link.

## Privacy

eye-dm keeps your downloads, settings and history on your computer. Passwords you save in it go to your system's secure storage (Keychain on macOS, Credential Manager on Windows). It connects only to the servers you download from, and to GitHub to check for updates. Read the full **[privacy policy](https://eye-dm.github.io/privacy)**.

## Getting Help

- **Questions:** see the [FAQ](https://eye-dm.github.io/#questions).
- **Bugs and ideas:** [open an issue](https://github.com/eye-dm/releases/issues). Please include your eye-dm version, your system (for example macOS 15 on Apple silicon, or Windows 11), and the link you tried, if you can share it.
- **Release notes:** every version is listed on the [releases page](https://github.com/eye-dm/releases/releases).

## Acknowledgements

eye-dm builds on excellent open-source projects, each under its own license: [Tauri](https://tauri.app), [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org) and [QuickJS](https://bellard.org/quickjs/).

## Legal

By downloading or using eye-dm you agree to the [Terms of Service](https://eye-dm.github.io/terms). Download only content you own or have permission to download.

Apple, Mac and macOS are trademarks of Apple Inc. Windows is a trademark of Microsoft Corporation. YouTube is a trademark of Google LLC. Internet Download Manager is a trademark of Tonec Inc. eye-dm is not affiliated with or endorsed by these companies.
