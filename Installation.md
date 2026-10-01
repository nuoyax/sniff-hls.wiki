# Installation

**English** | [简体中文](Installation.zh-CN)

Sniffls is distributed as source — you build it locally and load the unpacked extension. There is no store listing; everything below is offline.

## Prerequisites

- [Node.js](https://nodejs.org/) 18+ and npm (or pnpm/yarn)
- A Chromium-based browser (Chrome / Edge 109+), Firefox 115+, or Safari 16+
- For Safari only: Xcode (a Safari Web Extension must be wrapped in an Xcode project)

## Build

```bash
git clone https://github.com/nuoyax/sniff-hls.git sniff-hls
cd sniff-hls
npm install
npm run build            # Chrome/Edge (Chromium MV3)
npm run build:firefox    # Firefox
npm run build:safari     # Safari (requires Xcode to package)
```

Build output lands in `.output/`:

| Folder | Browser |
|---|---|
| `.output/chrome-mv3/` | Chrome & Edge |
| `.output/firefox-mv3/` | Firefox |
| `.output/safari-mv3/` | Safari |

> Prefer a visual guide? Open [`docs/install.html`](https://github.com/nuoyax/sniff-hls/blob/master/docs/install.html) — a single-page tabbed installer (Chrome / Edge / Firefox / Safari) with copy-to-clipboard commands and per-browser load steps.

## Chrome

1. Run `npm run build`.
2. Open `chrome://extensions`.
3. Toggle **Developer mode** (top-right).
4. Click **Load unpacked**.
5. Select the `.output/chrome-mv3/` folder.
6. The Sniffls icon appears in the toolbar. Pin it for easy access.

## Microsoft Edge

1. Run `npm run build` (same Chromium build as Chrome).
2. Open `edge://extensions`.
3. Toggle **Developer mode** (left sidebar).
4. Click **Load unpacked**.
5. Select the `.output/chrome-mv3/` folder.

## Firefox

> ⚠️ Temporary add-ons are removed when Firefox closes. For a permanent install, sign via [addons.mozilla.org](https://addons.mozilla.org/developers/) or use a Firefox Developer/ESR edition with signed loading.

1. Run `npm run build:firefox`.
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…**.
4. Select the file `.output/firefox-mv3/manifest.json`.
5. The extension loads immediately and survives until you restart Firefox.

To package a distributable `.xpi`:

```bash
npm run zip:firefox
# → .output/firefox-mv3.zip
```

## Safari

Safari App Extensions require Xcode. The WXT Safari build produces sources you wrap in an Xcode project:

1. Run `npm run build:safari`.
2. Open Xcode → create a **Safari Web Extension** target wrapping `.output/safari-mv3/`.
3. Build & run → enable the extension under **Safari → Settings → Extensions**.
4. Allow it in **Develop → [your extension]**.

> Safari limitations: no proxy support (it uses the same hidden-page download host as other browsers).

## Next steps

- [Quick Start](Quick-Start) — detect your first stream
- [Features](Features) — what the extension can do
- [FAQ](FAQ) — common issues
