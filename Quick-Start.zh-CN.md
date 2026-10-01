# 快速开始

[English](Quick-Start) | **简体中文**

## 嗅探并下载一条流

1. **打开一个播放 HLS 视频的页面**。工具栏徽标会显示嗅探到的 m3u8 数量。
2. **点击 Sniffls 图标**。弹窗会列出检测到的每条流及其可用的清晰度。
3. **选择清晰度**（如有多个），点击 **下载**。
4. 在弹窗中查看进度，或打开 **下载管理器**（工具栏图标 → 列表图标）查看实时进度与历史记录。
5. 文件会进入**浏览器原生下载列表**。

> **提示 —— X（Twitter）：** 先在 x.com / twitter.com 上播放视频，让 amplify m3u8 发出请求；Sniffls 会嗅探 `video.twimg.com`。之后在弹窗中下载即可。

## 弹窗

![弹窗预览 —— 检测到的流、清晰度选择、实时下载进度](https://raw.githubusercontent.com/nuoyax/sniff-hls/master/docs/images/popup-preview.svg)

## 下载管理器

![管理器预览 —— 带状态的历史列表、实时进度、分页](https://raw.githubusercontent.com/nuoyax/sniff-hls/master/docs/images/manager-preview.svg)

## 设置

![设置预览 —— 检测、下载、代理](https://raw.githubusercontent.com/nuoyax/sniff-hls/master/docs/images/options-preview.svg)

### 选项页

| 设置项 | 作用 |
|---|---|
| **自动嗅探** | 开关网络嗅探 |
| **DOM 扫描** | 开关按需页面扫描 |
| **输出格式** | 自动（MP4 → TS 回退）/ 始终 MP4 / 始终 TS |
| **并发数** | 1–20 个并行分片请求 |
| **默认清晰度** | 最高 / 最低码率 |
| **下载目录** | 绝对路径（如 `D:\Videos`），带文件夹选择器 |
| **代理** | HTTP / HTTPS / SOCKS5（点击保存后生效，重启后保留） |
| **保存 / 恢复默认值** | 修改先进入草稿态，保存后才生效 |
| **语言** | 页头切换（English / 简体中文，默认 English） |
| **通知、使用统计、调试日志** | 可选项 |

## 下一步

- [功能](Features.zh-CN) —— 完整能力列表
- [常见问题](FAQ.zh-CN) —— 故障排查与限制
