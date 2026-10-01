# Sniffls — Documentation

**English** | [简体中文](Home.zh-CN)

Sniffls is a cross-browser extension that **auto-detects m3u8 (HLS) streams** on web pages and **downloads them as MP4** — straight into your browser's native download list. No desktop app, no ffmpeg, no external tools.

Built with **WXT + React + TypeScript + Tailwind**. One codebase → **Chrome / Edge / Firefox / Safari** (Manifest V3).

## Pages

| Page | What's in it |
|---|---|
| [Installation](Installation) | Build from source and load the unpacked extension in each browser |
| [Quick Start](Quick-Start) | First run: detect a stream and download it |
| [Features](Features) | Detection, MP4 transmux, quality picker, download manager, settings |
| [FAQ](FAQ) | Common questions, limitations, DRM |
| [Privacy](Privacy) | What leaves your browser and how permissions are used |
| [Development](Development) | Project layout, testing, architecture notes |

## Quick links

- **Repository:** https://github.com/nuoyax/sniff-hls
- **One-page visual installer:** [`docs/install.html`](https://github.com/nuoyax/sniff-hls/blob/master/docs/install.html)
- **Issues:** https://github.com/nuoyax/sniff-hls/issues
- **License:** MIT

## Supported browsers

| Browser | Support | Engine host |
|---|---|---|
| Chrome 109+ | ✅ Full | Hidden extension page (`download-runner`) |
| Edge 109+ | ✅ Full | Hidden extension page (`download-runner`) |
| Firefox 115+ | ✅ Full | Hidden extension page (`download-runner`) |
| Safari 16+ | ⚠️ Best-effort | Hidden extension page (no proxy API) |

## At a glance

- Auto-detect m3u8 via network sniffing + on-demand DOM scan
- Download as MP4 by transmuxing (no re-encode), with `.ts` fallback
- AES-128 decryption via WebCrypto (RFC 8216)
- Quality picker, concurrent segment fetcher, download manager with history
- X (Twitter) amplify HLS support
- Per-extension proxy for restricted networks
- Telemetry off by default; nothing leaves your browser
