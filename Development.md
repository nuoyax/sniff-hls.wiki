# Development

**English** | [简体中文](Development.zh-CN)

## Commands

```bash
npm install
npm run dev            # Chrome, hot-reload via WXT
npm run dev:firefox    # Firefox dev
npm test               # run engine unit tests (vitest)
npm run typecheck      # tsc --noEmit
npm run build          # production build (Chrome/Edge)
npm run zip            # package .zip for distribution
```

## Project structure

```
src/
├─ entrypoints/        # WXT entrypoints
│  ├─ background.ts        # SW: detection, routing, badge, job dispatch
│  ├─ popup/               # detected-streams popup UI
│  ├─ options/             # settings UI
│  ├─ download-manager/    # live + history UI
│  ├─ download-runner/     # download engine host (hidden page, all browsers)
│  ├─ offscreen/           # Chromium offscreen entry (not the download host)
│  └─ content.ts           # on-demand DOM scanner
├─ lib/
│  ├─ detection/           # webRequestObserver, urlNormalizer, qualityProbe, badge
│  ├─ state/               # sessionStore, settingsStore, historyStore
│  ├─ engine/              # engine, m3u8Parser, segmentPool, aesDecryptor,
│  │                       # transmuxer, blobAssembler, fmp4Merge (mediabunny),
│  │                       # containerDetect, hostManager, hostProtocol, hostRuntime
│  ├─ platform/            # browser shim, featureDetect, downloadsShim, proxyShim, messaging
│  └─ types, errors, log
├─ components/         # React UI (Stich-style design system)
└─ assets/styles.css   # Tailwind + design tokens
tests/                 # engine + parser unit tests
```

## Architecture

The extension is layered: a **UI layer** (React + Tailwind, WXT entrypoints) sits on top of a **background service worker** that observes network requests and dispatches jobs, which in turn hands work to a **download engine** hosted in a hidden extension page (`download-runner`).

The engine host is a hidden page rather than an offscreen document because offscreen documents cannot call `chrome.downloads`. See [Privacy](Privacy) for the related permission notes.

## Testing

Engine internals are unit-tested with Vitest:

| Test file | Covers |
|---|---|
| `tests/m3u8Parser.test.ts` | master/media playlists, AES-128 keys, byteranges, init segments, demuxed AUDIO groups |
| `tests/urlNormalizer.test.ts` | m3u8 detection, wrapper `?url=` unwrap, URL normalization, filename derivation |
| `tests/containerDetect.test.ts` | MPEG-TS vs fMP4/CMAF detection |
| `tests/aesDecryptor.test.ts` | IV derivation, decryptor passthrough/error paths |

```bash
npm test
```
