<h1 align="center">Nyxor Download Manager</h1>

<p align="center">
  Resumable HTTP/HTTPS acceleration, BitTorrent, 8K media extraction, live stream DVR, and file sharing for Windows 10 &amp; 11.
</p>

<p align="center">
  <a href="https://github.com/UacoderSYS/Nyxor-Download-Manager/releases/latest"><img alt="Latest release v2.2.1.3" src="https://img.shields.io/badge/Release-v2.2.1.3-2563EB?style=for-the-badge&amp;logo=github&amp;logoColor=white"></a>
  <a href="#get-started"><img alt="Windows 10 and 11 64-bit" src="https://img.shields.io/badge/Windows-10%20%26%2011%20x64-1E293B?style=for-the-badge"></a>
  <a href="#architecture"><img alt=".NET Framework 4.8.1 and Rust" src="https://img.shields.io/badge/Core-.NET%204.8.1%20%2B%20Rust-0F172A?style=for-the-badge&amp;logo=rust&amp;logoColor=white"></a>
  <a href="https://nyxorlabs.com"><img alt="Official Website" src="https://img.shields.io/badge/Website-nyxorlabs.com-0D9488?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#media">Media &amp; DVR</a> ·
  <a href="#torrents">BitTorrent</a> ·
  <a href="#browser-extension">Extension</a> ·
  <a href="#tools">Warp &amp; Studio</a> ·
  <a href="#diagnostics">Diagnostics</a> ·
  <a href="#get-started">Get Started</a> ·
  <a href="#contact">Support</a>
</p>

<p align="center">
  <a href="https://github.com/UacoderSYS/Nyxor-Download-Manager/releases/latest">
    <img src="assets/nyxor-preview.webp" alt="Nyxor Download Manager live interface preview — adaptive Rust engine, Speed Scope, Swarm Matrix, and frosted-glass browser extension" width="880">
  </a>
</p>

<p align="center">
  <sub>
    Live preview of Nyxor Download Manager ·
    <a href="https://github.com/UacoderSYS/Nyxor-Download-Manager/releases/latest">Download v2.2.1.3 (11.48 MB)</a> ·
    <a href="https://www.youtube.com/@nyxorlabs">Watch full 1080p60 showcase on YouTube</a>
  </sub>
</p>

<a name="overview"></a>

## Overview

Nyxor brings direct multi-segment downloads, BitTorrent &amp; magnet transfers, 8K video/audio capture, live recording, media conversion, and local/remote file sharing into one native Windows desktop application.

If a connection drops halfway through a large transfer, Nyxor tracks every byte range written to disk, validates server ranges on reconnect, and resumes cleanly without corrupting the destination file. Direct downloads, media streams, and torrents all live in the same queue.

| Module | What It Does |
| :--- | :--- |
| **Rust Download Core (`nyxor_core.dll`)** | Adaptive multi-segment HTTP/HTTPS engine (up to 128 parallel streams), range validation, expired link renewal, and crash-safe disk merging. |
| **Media Grabber &amp; Live DVR** | Video and audio downloads up to 8K 60fps with subtitle, dubbed audio, and track selection, plus stabilized HLS/DASH/FLV live recording. |
| **BitTorrent &amp; Magnet Client** | Native `.torrent` and `magnet:?` support with pre-download file selection, SHA-1/v2 piece verification, and sequential playback mode. |
| **Browser Extension (`v2.2.1.20`)** | Redesigned frosted-glass Manifest V3 companion for Chrome &amp; Edge with faster media capture and strictly local IPC. |
| **Nyxor Warp** | Share finished downloads over local Wi-Fi (QR + PIN), remote tunnel, or cloud with a responsive mobile and desktop UI. |
| **Nyxor Media Studio** | Integrated preview, frame/keyframe trimming with undo, GPU-accelerated conversion across 10 formats, MP3 Studio, and EBU R128 loudness normalization. |
| **Site Grabber** | Crawls web pages into a categorized file tree (video, audio, images, archives, documents) for batch queuing. |
| **Download Diagnostics** | Built-in health scanner that verifies core component hashes, repairs damaged files automatically, and exports sanitized reports. |

[![Nyxor workspace with the download queue, live telemetry, and quick controls](https://github.com/user-attachments/assets/63913aa4-91e1-47db-8723-95221073a098)](https://github.com/user-attachments/assets/63913aa4-91e1-47db-8723-95221073a098)

<a name="architecture"></a>

## Architecture

The desktop interface is built in **VB.NET (.NET Framework 4.8.1)** with a custom double-buffered GDI+ rendering pipeline tuned for smooth scrolling and low background overhead. Performance-critical networking and disk assembly run inside native compiled libraries: **`nyxor_core.dll`** (Rust) for HTTP/HTTPS segmentation and BitTorrent, and **`Nyxor Media\nyxor_media.dll`** for media remuxing, probing, and processing.

```mermaid
flowchart LR
    ext["Browser Extension (MV3)"] -->|"nativeMessaging / 127.0.0.1"| app["Nyxor Desktop (.NET 4.8.1)"]
    app --> core["Rust Engine (nyxor_core.dll)"]
    app --> media["Media Engine (nyxor_media.dll)"]
    app --> diag["ReleaseGuard &amp; Diagnostics"]
    core --> net["Adaptive HTTP/HTTPS &amp; BitTorrent"]
    media --> out["Muxing, Live DVR &amp; Media Studio"]
```

### Reliable Resume &amp; Crash-Safe Assembly

```mermaid
flowchart LR
    fetch["Download byte ranges"] --> check{"All ranges verified?"}
    check -->|"No (drop / pause)"| renew["Validate headers or renew link"]
    renew --> fetch
    check -->|"Yes"| verify["Verify segment order &amp; sizes"]
    verify --> merge["Assemble &amp; verify final file"]
```

- **Adaptive connection scaling:** Starts smoothly and scales parallel streams (up to 128) based on real throughput and network conditions, handing remaining ranges to idle workers near completion.
- **Strict resume checks:** Validates `HTTP 206` ranges, `ETag`/`Last-Modified`, and byte offsets on every reconnect so incomplete data is never appended silently.
- **Disk-aware merging:** Verifies every segment's order and exact length before merging, keeping segments intact until the output file is confirmed whenever free disk space allows.

[![Live telemetry inspector showing per-segment Swarm Matrix and Speed Scope](https://github.com/user-attachments/assets/a6d8e414-7df7-4237-954b-31d1f18492b4)](https://github.com/user-attachments/assets/a6d8e414-7df7-4237-954b-31d1f18492b4)

<a name="media"></a>

## Media Grabber &amp; Live DVR

Paste a video, playlist, or broadcast link to inspect available formats up to **8K at 60 fps**, pick alternate or dubbed audio languages, and embed or save subtitles cleanly into `MP4` or `MKV`.

- **Built-in direct extraction &amp; multi-language audio:** Standard downloads work out of the box, with optional one-click `yt-dlp` integration inside **Settings** for extended site coverage and dubbed audio tracks.
- **Stabilized live stream recording:** Captures live `HLS`, `DASH`, and `FLV` broadcasts with improved A/V synchronization, accurate duration tracking, optional stop timers, ad-break filtering on supported sources, and clean `MP4` finalization.
- **Expired link renewal:** When temporary media URLs expire mid-download or on retry, Nyxor attempts automatic link renewal while preserving saved progress and verifying file identity before resuming.

[![Media Grabber showing resolution, dubbed audio track, and subtitle selection](https://github.com/user-attachments/assets/2c5b519c-b80d-453a-a196-ed5218e8086e)](https://github.com/user-attachments/assets/2c5b519c-b80d-453a-a196-ed5218e8086e)

<a name="torrents"></a>

## BitTorrent &amp; Magnet

Open `.torrent` files or `magnet:?` links natively without installing a separate client:
- **Selective file tree:** Choose which files to download and set individual file priorities before starting.
- **Sequential mode:** Download pieces in order so supported video files can be previewed while transferring.
- **Piece verification &amp; swarm controls:** Continuous SHA-1 / BitTorrent v2 piece checks, live peer/seed/tracker inspection, manual tracker addition, peer blocking, and automatic stop-seeding on completion.

<a name="browser-extension"></a>

## Browser Extension (`v2.2.1.20`)

The redesigned frosted-glass **Nyxor Browser Integration** extension for **Google Chrome** and **Microsoft Edge** captures direct file downloads and displays a compact floating control over supported web media.

- Send videos, select qualities/subtitles, extract audio, save image galleries, or grab a frame snapshot directly from the browser.
- **Strictly local communication:** Connects only to your local desktop app via `nativeMessaging` (`com.nyxor.downloadmanager.bridge`) and loopback ports `127.0.0.1:20260–20262` with token and origin isolation. If Nyxor Desktop is closed, downloads fall back cleanly to your browser.

<p>
  <a href="https://chromewebstore.google.com/detail/nyxor-browser-integration/fmbpmhpahecfneoanghjcdnoiipgagon"><img alt="Chrome Web Store" src="https://img.shields.io/badge/Chrome-Web%20Store-15803D?style=flat-square&amp;logo=googlechrome&amp;logoColor=white"></a>
  <a href="https://microsoftedge.microsoft.com/addons/detail/nyxor-browser-integration/dlnncpfaaejjbdgkfabhjjnnjhhboapp"><img alt="Microsoft Edge Add-ons" src="https://img.shields.io/badge/Edge-Add--ons-0369A1?style=flat-square&amp;logo=microsoftedge&amp;logoColor=white"></a>
</p>

<a name="tools"></a>

## Nyxor Warp, Media Studio &amp; Site Grabber

- **Nyxor Warp:** Share completed downloads directly to your phone, tablet, or other devices over local Wi-Fi (QR code + PIN with no size caps), remote tunnel, or cloud sharing — backed by a responsive mobile and desktop web UI and clean automatic shutdown on exit.
- **Nyxor Media Studio:** Built-in mini preview screen with timeline scrubbing, flexible range trimming and middle-cut removal with undo, FastStart `MP4` remuxing, `EBU R128` loudness normalization, MP3 Studio with cover art, and GPU-accelerated conversion.
- **Site Grabber:** Crawls target pages into an interactive tree of videos, audio, images, documents, and archives for batch queuing.

<details>
<summary>Supported Media Studio formats &amp; hardware encoders</summary>

- **Formats:** `MP4` (H.264 / H.265), `MKV`, `WebM` (VP9 + Opus), `MOV`, `AVI`, `GIF`, `MP3`, `M4A` (AAC), `WAV`, `FLAC`.
- **Hardware Acceleration:** NVIDIA `NVENC`, Intel `Quick Sync (QSV)`, and AMD `AMF` (with multi-core CPU fallback).

</details>

<a name="diagnostics"></a>

## Download Diagnostics, Privacy &amp; Updates

- **Download Diagnostics:** Run an on-demand health scan from inside Nyxor to verify all pinned binary and runtime components against their SHA-256 digests, automatically repair missing or damaged files from the local recovery cache, and export sanitized diagnostic reports (no download URLs, filenames, credentials, or personal data included).
- **Rollback-Safe Updates:** Starting from `v2.2.1.3`, in-app updates stage and verify every file before swapping and automatically roll back to the previous working version if startup fails.
- **Local-First Privacy:** All downloads, torrent transfers, media conversions, and browser bridge handoffs run directly on your machine. Includes a built-in `MD5` / `SHA-1` / `SHA-256` file checksum tool.

<a name="get-started"></a>

## Get Started

1. Download **`NyxorDM.exe`** from the [latest release](https://github.com/UacoderSYS/Nyxor-Download-Manager/releases/latest) (or the [official R2 mirror](https://pub-9891565eac7d4d1fb6c1d9a86ce21c3a.r2.dev/NyxorDM.exe)).
2. Run the installer on **Windows 10 or Windows 11 (64-bit)** with `.NET Framework 4.8.1`.
3. Press **`Ctrl+N`** to add a single download or **`Ctrl+B`** to queue links in bulk.

> **Upgrading from v2.1.5.0 or earlier:** Run `NyxorDM.exe` directly to migrate cleanly to the new `v2.2.1.3` package layout while preserving your download queue, settings, and license. Future updates from `v2.2.1.3` onward work in-app.

**Trial &amp; License:** Includes a full-featured **14-day free trial** (no credit card required), followed by a one-time **$15 USD lifetime license** via [nyxorlabs.com/checkout](https://nyxorlabs.com/checkout).

### Release Checksums &amp; Verification (`v2.2.1.3`)

| File | Size | SHA-256 | VirusTotal |
| :--- | :--- | :--- | :--- |
| `NyxorDM.exe` *(Installer)* | 11.48 MB | `8483cf69c305d597d9fd1d62555e00b3a98cce77d2b88d2c1334294c85aa11a7` | [Report](https://www.virustotal.com/gui/file/8483cf69c305d597d9fd1d62555e00b3a98cce77d2b88d2c1334294c85aa11a7) |
| `NXR.exe` *(Core Binary)* | 6.37 MB | `bcbd5456929202d0fd1b17cc15c0efab479d94bcca20b6da506b3db8f47533ed` | [Report](https://www.virustotal.com/gui/file/bcbd5456929202d0fd1b17cc15c0efab479d94bcca20b6da506b3db8f47533ed) |

<details>
<summary>Verify your download with PowerShell</summary>

```powershell
Get-FileHash -Algorithm SHA256 .\NyxorDM.exe
```

Compare the returned digest with the `SHA-256` column above for the exact release you downloaded.

</details>

## Desktop Settings, Languages &amp; Shortcuts

- **Themes &amp; Languages:** Full **Fluent Dark** and **Soft Alabaster Light** themes with 6 accent presets and built-in localization for **7 languages** — English, Arabic (full RTL), Spanish, French, German, Portuguese, and Russian.
- **Networking &amp; Scheduling:** Live speed limiter, download scheduler, category auto-sorting, and `HTTP` / `HTTPS` / `SOCKS4` / `SOCKS5` proxy support with authentication and latency testing.

<details>
<summary>Keyboard shortcuts</summary>

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+N` | Add a download link |
| `Ctrl+B` | Add links in bulk |
| `Ctrl+F` | Focus download search |
| `Space` | Pause or resume selected task |
| `Delete` | Remove selected task (list-only or delete files) |
| `Ctrl+A` | Select all tasks |
| `Ctrl+,` | Open Settings |

</details>

<a name="contact"></a>

## Support &amp; Links

- **Website:** [nyxorlabs.com](https://nyxorlabs.com) · **Changelog:** [nyxorlabs.com/changelog](https://nyxorlabs.com/changelog)
- **Community:** [Telegram](https://t.me/nyxorglobal) · [YouTube](https://www.youtube.com/@nyxorlabs)
- **Support Email:** [info@nyxorlabs.com](mailto:info@nyxorlabs.com) · [nyxorlabs@gmail.com](mailto:nyxorlabs@gmail.com)

---

<sub>Developed by <strong>Uacoder</strong> · © 2026 Nyxor Labs. All rights reserved.</sub>
