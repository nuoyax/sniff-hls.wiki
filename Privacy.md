# Privacy & Permissions

**English** | [简体中文](Privacy.zh-CN)

## What leaves your browser

**Nothing, except the segments you download.**

- Telemetry is **OFF by default**. Even when enabled, only anonymous feature-usage counters are collected — never URLs, page titles, or file contents.
- All detection and downloading happens locally in your browser.
- The m3u8 segments are fetched directly from the originating CDN — they do not pass through any server operated by this project.
- DRM-encrypted streams (Widevine/FairPlay/PlayReady, SAMPLE-AES) are **not** circumvented; they fall back to raw `.ts` when decryption is unsupported, or fail gracefully.

## Permissions

| Permission | Why it is needed |
|---|---|
| `webRequest` + `host_permissions: <all_urls>` | Sniff m3u8 network requests on any site; fetch segments cross-origin without CORS. |
| `storage` | Persist settings and history; `storage.session` for ephemeral per-tab detections. |
| `downloads` | Hand the final file to your browser's download list (called from the runner page). |
| `offscreen` (Chromium only) | Declared for Chromium compatibility; the download engine itself runs in `download-runner` because offscreen documents cannot use `chrome.downloads`. |
| `scripting` + `tabs` | On-demand DOM scan; read the active tab's URL for naming. |
| `notifications` | Optional completion/error notifications. |
| `proxy` (Chrome / Edge / Firefox) | Per-extension proxy override for restricted networks. Required on MV3 (Chrome omits `proxy` if listed only under `optional_permissions`). |

> The `<all_urls>` permission triggers a "read and change all your data" prompt. This is unavoidable for the core feature (sniffing + downloading m3u8 from any site). The extension never uploads page data anywhere.
