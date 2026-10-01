# 隐私与权限

[English](Privacy) | **简体中文**

## 什么数据会离开浏览器

**除了你自己下载的分片之外，没有任何数据离开。**

- 遥测**默认关闭**。即便开启，也只收集匿名的功能使用计数——绝不包含 URL、页面标题或文件内容。
- 所有嗅探与下载都在浏览器本地完成。
- m3u8 分片直接从源 CDN 获取，不经过本项目运营的任何服务器。
- DRM 加密流（Widevine/FairPlay/PlayReady、SAMPLE-AES）**不会**被绕过；在不支持解密时回退为原始 `.ts`，或优雅失败。

## 权限说明

| 权限 | 用途 |
|---|---|
| `webRequest` + `host_permissions: <all_urls>` | 在任意站点嗅探 m3u8 网络请求；跨域抓取分片，绕过 CORS。 |
| `storage` | 保存设置与历史；`storage.session` 用于按标签页的临时检测结果。 |
| `downloads` | 把最终文件交给浏览器下载列表（由 runner 页调用）。 |
| `offscreen`（仅 Chromium） | 为兼容 Chromium 而声明；下载引擎本身运行在 `download-runner`，因为 offscreen 文档无法使用 `chrome.downloads`。 |
| `scripting` + `tabs` | 按需 DOM 扫描；读取当前标签页 URL 用于命名。 |
| `notifications` | 可选的完成/错误通知。 |
| `proxy`（Chrome / Edge / Firefox） | 受限网络下的扩展级代理覆盖。MV3 下为必需权限（若只列在 `optional_permissions` 中，Chrome 会忽略它）。 |

> `<all_urls>` 权限会触发「读取和更改您在所有网站上的所有数据」提示。这是核心功能（在任意站点嗅探并下载 m3u8）所必需的。扩展不会把页面数据上传到任何地方。
