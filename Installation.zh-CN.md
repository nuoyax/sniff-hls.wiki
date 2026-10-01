# 安装

[English](Installation) | **简体中文**

Sniffls 以源码形式分发——你在本地构建，然后以「加载已解压的扩展程序」方式载入。没有应用商店版本，以下步骤全部离线完成。

## 前置要求

- [Node.js](https://nodejs.org/) 18+ 及 npm（或 pnpm/yarn）
- Chromium 内核浏览器（Chrome / Edge 109+）、Firefox 115+ 或 Safari 16+
- 仅 Safari 需要：Xcode（Safari Web Extension 必须包在 Xcode 工程中）

## 构建

```bash
git clone https://github.com/nuoyax/sniff-hls.git sniff-hls
cd sniff-hls
npm install
npm run build            # Chrome/Edge（Chromium MV3）
npm run build:firefox    # Firefox
npm run build:safari     # Safari（需要 Xcode 打包）
```

构建产物位于 `.output/`：

| 目录 | 浏览器 |
|---|---|
| `.output/chrome-mv3/` | Chrome 与 Edge |
| `.output/firefox-mv3/` | Firefox |
| `.output/safari-mv3/` | Safari |

> 想看图文版？打开 [`docs/install.html`](https://github.com/nuoyax/sniff-hls/blob/master/docs/install.html)——单页分标签安装器（Chrome / Edge / Firefox / Safari），带一键复制命令和各浏览器的加载步骤。

## Chrome

1. 执行 `npm run build`。
2. 打开 `chrome://extensions`。
3. 打开右上角的 **开发者模式**。
4. 点击 **加载已解压的扩展程序**。
5. 选择 `.output/chrome-mv3/` 目录。
6. 工具栏出现 Sniffls 图标，可固定以便随时使用。

## Microsoft Edge

1. 执行 `npm run build`（与 Chrome 使用同一份 Chromium 构建）。
2. 打开 `edge://extensions`。
3. 打开左侧的 **开发人员模式**。
4. 点击 **加载解压缩的扩展**。
5. 选择 `.output/chrome-mv3/` 目录。

## Firefox

> ⚠️ 临时附加组件会在 Firefox 关闭后被移除。若要永久安装，请通过 [addons.mozilla.org](https://addons.mozilla.org/developers/) 签名，或使用 Firefox Developer/ESR 版本进行签名加载。

1. 执行 `npm run build:firefox`。
2. 打开 `about:debugging#/runtime/this-firefox`。
3. 点击 **临时载入附加组件…**。
4. 选择文件 `.output/firefox-mv3/manifest.json`。
5. 扩展立即加载，并保留至 Firefox 重启前。

打包可分发的 `.xpi`：

```bash
npm run zip:firefox
# → .output/firefox-mv3.zip
```

## Safari

Safari App Extension 需要 Xcode。WXT 的 Safari 构建产出源码，由你包进 Xcode 工程：

1. 执行 `npm run build:safari`。
2. 打开 Xcode → 新建 **Safari Web Extension** target，包装 `.output/safari-mv3/`。
3. 构建并运行 → 在 **Safari → 设置 → 扩展** 中启用该扩展。
4. 在 **开发 → [你的扩展]** 中允许运行。

> Safari 限制：不支持代理（与其他浏览器一样使用隐藏页作为下载宿主）。

## 下一步

- [快速开始](Quick-Start.zh-CN) —— 嗅探第一条流
- [功能](Features.zh-CN) —— 扩展能做什么
- [常见问题](FAQ.zh-CN) —— 常见故障
