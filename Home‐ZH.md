# TG Downloader v1.0 | 极速下载 & 解锁受限内容

[English](Home) | **简体中文**

基于 Python、CustomTkinter 与 Telethon 构建的高性能桌面端 Telegram 媒体下载器。专为**突破限制下载受保护文件**（支持保存官方 Telegram 客户端禁止下载/转发的频道与群组媒体）以及**大幅提升 Telegram 下载速度**而打造，采用多进程 **Scatter-Gather** 架构、独立 TCP 连接池与限速连接自动轮换技术。

## 核心优势

- **解锁受限内容（禁止保存/转发内容）：** 只要您的账号有权查看目标频道、群组或帖子，即可直接通过 MTProto 协议（`GetFileRequest`）拉取原始媒体流，轻松下载官方客户端禁用“保存/转发”的图片、视频、文档与音频。
- **Telegram 下载极速加速：** 突破官方单连接限速瓶颈，将文件切分为 2 MB 分片并通过多进程 + 多条并发 TCP 连接同步下载，结合 `cryptg` 硬件级 AES 解密与 `aiofiles` 异步磁盘写入，充分榨干本地网络带宽。

## 文档导航

- **[安装与快速开始 (Installation-and-Quick-Start-ZH)](Installation-and-Quick-Start-ZH)** — 系统要求、解压注意事项、`API ID` / `API Hash` 获取、验证码/2FA 登录与本地存储说明。
- **[链接筛选与核心特性 (URL-Filters-and-Features-ZH)](URL-Filters-and-Features-ZH)** — 链接筛选语法表（`@photos`、`@videos`、`?single`、`?comment=`）、关键词搜索、一键去重与多进程架构说明。
- **[常见问题与故障排除 (Troubleshooting-and-FAQ-ZH)](Troubleshooting-and-FAQ-ZH)** — 启动异常、FloodWait 冷却、`.tgdl` 断点续传、安全退出与隐私安全提示。

## 安全提示

请勿将 `config.json` 或 `session.txt` 上传至任何公开或私有代码仓库。任何获取 `session.txt` 字符串的人均可无需验证码直接登录您的 Telegram 账号。