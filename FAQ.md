# FAQ

**English** | [简体中文](FAQ.zh-CN)

## The extension detects nothing on this page

Check, in order:

- The video does not use HLS (plain MP4/WebM files are not playlists).
- Playback has not started — start the video so the player requests the m3u8.
- The stream is DRM-protected (see below).
- The request is blocked by browser policy or a network restriction — try enabling the proxy in Options.

You can also try a **DOM scan** from the popup, which finds playlists linked in the page markup even before playback.

## Does it support live streams?

Not in this MVP. **VOD only** — live stream recording is planned. See [Features](Features) for the current limitation list.

## Does it support DRM?

No. DRM-encrypted content (Widevine / FairPlay / PlayReady, SAMPLE-AES) cannot be decrypted. Such streams fall back to raw `.ts` where possible, or fail with a clear message.

## Is any data uploaded?

No. Everything runs locally inside your browser — see [Privacy](Privacy).

## Do I need ffmpeg or a desktop app?

No. Transmuxing to MP4 happens inside the extension using `mux.js` and `mediabunny` (no re-encode). The result is handed to your browser's own download list.

## Which browsers are supported?

| Browser | Support |
|---|---|
| Chrome 109+ | ✅ Full |
| Edge 109+ | ✅ Full |
| Firefox 115+ | ✅ Full |
| Safari 16+ | ⚠️ Best-effort (no proxy API) |

## Why does installing ask to "read and change all your data"?

That is the `<all_urls>` host permission, which the core feature requires — the extension must be able to see m3u8 requests on any site and fetch their segments. Nothing is uploaded anywhere. The full rationale for each permission is in [Privacy](Privacy).

## Where do downloaded files go?

Into your **browser's native download list**. You can set an absolute download directory (e.g. `D:\Videos`) in the Options page.

## It fails on X (Twitter)

Play the video first so the amplify m3u8 is requested, then download from the popup. Private/protected media, DRM, or a blocked `video.twimg.com` still fail — enable a proxy in Options if the CDN is unreachable in your region. Live Spaces and non-HLS players are out of scope.

## How do I report a bug?

Open an issue at https://github.com/nuoyax/sniff-hls/issues with your browser and version, the page (if shareable), and what you expected versus what happened.

## What is the license?

MIT — see the [repository](https://github.com/nuoyax/sniff-hls).
