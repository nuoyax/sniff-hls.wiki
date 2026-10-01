# Sniffls — 文档

[English](Home) | **简体中文**

Sniffls 是一款跨浏览器扩展，能**自动嗅探网页上的 m3u8（HLS）流**，并**下载为 MP4**——直接进入浏览器原生下载列表。无需桌面程序、无需 ffmpeg、无需任何外部工具。

基于 **WXT + React + TypeScript + Tailwind** 构建，一套代码同时支持 **Chrome / Edge / Firefox / Safari**（Manifest V3）。

## 文档目录

| 页面 | 内容 |
|---|---|
| [安装](Installation.zh-CN) | 从源码构建，并在各浏览器中加载未打包扩展 |
| [快速开始](Quick-Start.zh-CN) | 首次使用：嗅探一条流并下载 |
| [功能](Features.zh-CN) | 嗅探、MP4 转封装、清晰度选择、下载管理器、设置 |
| [常见问题](FAQ.zh-CN) | 常见疑问、限制、DRM |
| [隐私](Privacy.zh-CN) | 什么数据会离开浏览器以及权限用途 |
| [开发](Development.zh-CN) | 项目结构、测试、架构说明 |

## 快速链接

- **仓库：** https://github.com/nuoyax/sniff-hls
- **单页可视化安装器：** [`docs/install.html`](https://github.com/nuoyax/sniff-hls/blob/master/docs/install.html)
- **问题反馈：** https://github.com/nuoyax/sniff-hls/issues
- **许可证：** MIT

## 支持的浏览器

| 浏览器 | 支持程度 | 引擎宿主 |
|---|---|---|
| Chrome 109+ | ✅ 完整 | 隐藏扩展页（`download-runner`） |
| Edge 109+ | ✅ 完整 | 隐藏扩展页（`download-runner`） |
| Firefox 115+ | ✅ 完整 | 隐藏扩展页（`download-runner`） |
| Safari 16+ | ⚠️ 尽力而为 | 隐藏扩展页（不支持代理 API） |

## 一目了然

- 通过网络嗅探 + 按需 DOM 扫描自动检测 m3u8
- 转封装下载为 MP4（不重新编码），并支持 `.ts` 回退
- 基于 WebCrypto 的 AES-128 解密（遵循 RFC 8216）
- 清晰度选择、并发分片抓取、带历史记录的下载管理器
- 支持 X（Twitter）amplify HLS
- 受限网络下的扩展级代理
- 遥测默认关闭；没有任何数据离开浏览器
