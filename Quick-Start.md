# Quick Start

**English** | [简体中文](Quick-Start.zh-CN)

## Detect and download a stream

1. **Open a page** that plays HLS video. The toolbar badge shows the number of detected m3u8 streams.
2. **Click the Sniffls icon.** The popup lists every detected stream with its quality renditions.
3. **Pick a quality** (if multiple) and click **Download**.
4. Watch progress in the popup, or open the **Download Manager** (toolbar icon → list icon) for live progress and history.
5. The file lands in your **browser's native download list**.

> **Tip — X (Twitter):** play the video on x.com / twitter.com first so the amplify m3u8 is requested; Sniffls sniffs `video.twimg.com`. Then download from the popup.

## Popup

![Popup preview — detected streams, quality picker, live download progress](https://raw.githubusercontent.com/nuoyax/sniff-hls/master/docs/images/popup-preview.svg)

## Download Manager

![Manager preview — history list with status, live progress, pagination](https://raw.githubusercontent.com/nuoyax/sniff-hls/master/docs/images/manager-preview.svg)

## Settings

![Options preview — detection, downloads, proxy](https://raw.githubusercontent.com/nuoyax/sniff-hls/master/docs/images/options-preview.svg)

### Options page

| Setting | What it does |
|---|---|
| **Auto-detect** | Toggle network sniffing on/off |
| **DOM scan** | Toggle on-demand page scan |
| **Output format** | Auto (MP4 → TS fallback) / Always MP4 / Always TS |
| **Concurrency** | 1–20 parallel segment fetches |
| **Default quality** | Highest / lowest bandwidth |
| **Download directory** | Absolute path (e.g. `D:\Videos`) with folder picker |
| **Proxy** | HTTP / HTTPS / SOCKS5 (applied via Save, persisted across restarts) |
| **Save / Reset to defaults** | Edits stay in a draft until saved |
| **Language** | Header switch (English / 简体中文, default English) |
| **Notifications, usage statistics, debug logging** | Optional extras |

## Next steps

- [Features](Features) — full capability list
- [FAQ](FAQ) — troubleshooting and limitations
