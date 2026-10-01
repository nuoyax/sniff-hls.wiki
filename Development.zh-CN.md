# 开发

[English](Development) | **简体中文**

## 常用命令

```bash
npm install
npm run dev            # Chrome，经 WXT 热重载
npm run dev:firefox    # Firefox 开发
npm test               # 运行引擎单元测试（vitest）
npm run typecheck      # tsc --noEmit
npm run build          # 生产构建（Chrome/Edge）
npm run zip            # 打包分发用 .zip
```

## 项目结构

```
src/
├─ entrypoints/        # WXT 入口
│  ├─ background.ts        # Service Worker：嗅探、路由、徽标、任务派发
│  ├─ popup/               # 检测到的流弹窗 UI
│  ├─ options/             # 设置 UI
│  ├─ download-manager/    # 实时 + 历史 UI
│  ├─ download-runner/     # 下载引擎宿主（隐藏页，全浏览器）
│  ├─ offscreen/           # Chromium offscreen 入口（非下载宿主）
│  └─ content.ts           # 按需 DOM 扫描器
├─ lib/
│  ├─ detection/           # webRequestObserver、urlNormalizer、qualityProbe、badge
│  ├─ state/               # sessionStore、settingsStore、historyStore
│  ├─ engine/              # engine、m3u8Parser、segmentPool、aesDecryptor、
│  │                       # transmuxer、blobAssembler、fmp4Merge（mediabunny）、
│  │                       # containerDetect、hostManager、hostProtocol、hostRuntime
│  ├─ platform/            # 浏览器适配、featureDetect、downloadsShim、proxyShim、messaging
│  └─ types、errors、log
├─ components/         # React UI（Stich 风格设计系统）
└─ assets/styles.css   # Tailwind + 设计令牌
tests/                 # 引擎与解析器单元测试
```

## 架构

扩展分为三层：**UI 层**（React + Tailwind，WXT 入口）之上是**后台 Service Worker**，负责监听网络请求并派发任务；任务再交给运行在隐藏扩展页（`download-runner`）中的**下载引擎**。

引擎宿主使用隐藏页而非 offscreen 文档，因为 offscreen 文档无法调用 `chrome.downloads`。相关权限说明见 [隐私](Privacy.zh-CN)。

## 测试

引擎内部逻辑使用 Vitest 做单元测试：

| 测试文件 | 覆盖内容 |
|---|---|
| `tests/m3u8Parser.test.ts` | 主/媒体播放列表、AES-128 密钥、byterange、init 段、分离 AUDIO 组 |
| `tests/urlNormalizer.test.ts` | m3u8 检测、`?url=` 包装解包、URL 归一化、文件名推导 |
| `tests/containerDetect.test.ts` | MPEG-TS 与 fMP4/CMAF 判定 |
| `tests/aesDecryptor.test.ts` | IV 推导、解密器透传/错误路径 |

```bash
npm test
```
