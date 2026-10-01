# Features

**English** | [简体中文](Features.zh-CN)

## Detection

- **Auto-detect m3u8 on every page** via network sniffing (`webRequest`) + on-demand DOM scan — including wrapper URLs that bury the real playlist in a `?url=` query.
- **Badge counter** on the toolbar icon showing detected streams for the current tab.
- **Quality picker** — lists every rendition from a master playlist; defaults to highest bandwidth.

## Download

- **Download as MP4** — transmuxes classic `.ts` HLS to fMP4 with `mux.js` (no re-encode). **CMAF/fMP4** playlists (`#EXT-X-MAP`) concat init + media; demuxed audio (`#EXT-X-MEDIA` + `AUDIO=`) is remuxed with [mediabunny](https://mediabunny.dev/). Automatic `.ts` fallback for classic TS when an unsupported cipher or unusual codec is used.
- **AES-128 decryption** via WebCrypto (explicit IV or sequence-derived, per RFC 8216).
- **Concurrent segment fetcher** with retry + exponential backoff (configurable 1–20).
- **Download manager** with live progress, history, retry, and clear.
- Files go to your **browser's native download list**.

## X (Twitter)

Amplify HLS on `video.twimg.com` (separate video/audio CMAF playlists) downloads as a single playable MP4 with audio. Open a post that plays video, wait for the badge, then download from the popup (pick quality if offered). If the CDN is blocked in your region, enable a proxy in Options or use the system/browser proxy.

## Networks

- **Proxy support** for restricted networks — per-extension proxy override.
- **Cross-browser** — Chrome, Edge, Firefox, Safari.

## Privacy

- **Telemetry is OFF by default.** Even when enabled, only anonymous feature-usage counters are collected — never URLs, page titles, or file contents.
- All detection and downloading happens locally in your browser. No data leaves your machine except the m3u8 segments you choose to download (fetched directly from the originating CDN).

See [Privacy](Privacy) for the full permission table.

## Limitations

- **VOD only** in this MVP — live stream recording is planned.
- DRM-encrypted streams (Widevine/FairPlay/PlayReady, SAMPLE-AES) cannot be decrypted; they fall back to raw `.ts` or fail with a clear message.
- Safari: no proxy support.
- **X (Twitter):** works for public amplify HLS (CMAF). Private/protected media, DRM, or CDN blocks still fail — use a proxy if `video.twimg.com` is unreachable. Live Spaces / non-HLS players are out of scope.
