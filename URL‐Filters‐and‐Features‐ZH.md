# 链接筛选与核心特性

[English](URL-Filters-and-Features) | **简体中文**

## 链接筛选语法示例

| 输入链接格式 | 扫描行为 |
| :--- | :--- |
| `https://t.me/channel` | 扫描频道内全部图片、视频、文档与音频 |
| `https://t.me/channel@videos` | 仅扫描视频 |
| `https://t.me/channel@photos@files` | 仅扫描图片与文档/压缩包 |
| `https://t.me/channel/123` | 扫描第 `123` 号帖子（若为相册则自动展开整组） |
| `https://t.me/channel/123?single` | 仅扫描第 `123` 号单个文件，不展开整组相册 |
| `https://t.me/channel/123?comment=456` | 扫描第 `123` 号帖子下方的指定评论 `456` |

## 核心特性

- **MTProto 直连下载受限内容：** 支持私有频道、禁止转发/保存频道、邀请链接（`t.me/+...`）、相册组图与评论区附件下载。
- **多进程 Scatter-Gather 引擎：** 通过独立子进程（`multiprocessing`）绕过 Python GIL 限制，在多核 CPU 上并行执行 AES 解密与分片下载。
- **多通道 TCP 连接池（`DownloadSenderPool`）：** 每个进程建立多条优化参数的 `MTProtoSender` TCP 连接（开启 `TCP_NODELAY` 与 4 MB 接收缓冲区），将 2 MB 文件分片分配至不同连接并发下载。
- **智能测速与连接轮换（Auto-Recycle & Auto-Probe）：** 实时监测每条 TCP 连接的 EMA 吞吐速率（`MB/s`）。当单条连接被 Telegram 限速（约 0.5 MB/s）时，自动断开并重建新的 TCP Socket。
- **动态尾部带宽调度：** 当批量任务接近尾声、并发文件数减少时，自动将空闲连接预算分配给剩余大文件，减少拖尾等待时间。
- **全局 FloodWait 协调网关：** 同一进程内的并发分片共享速率限制冷却时间，不消耗重试次数，并在界面实时显示倒计时。
- **原子化断点续传与历史去重：** 使用 `.tgdl` 原子写入（`.tmp` + `os.replace`）记录已完成分片，崩溃或手动停止后可无缝续传；自动记录已下载消息 ID，跳过重复任务。
- **智能链接解析与关键词搜索：** 支持公开/私有频道、邀请链接（`t.me/+...`）、单条帖子（`?single` / `@1`）、相册组图、评论区媒体（`?comment=...`）、组合后缀（`@photos`、`@videos`、`@files`、`@audio`），以及 Unicode 标准化与 `|`（或逻辑）多关键词检索。
- **极速元数据去重机制：** 扫描阶段自动过滤时长为 `00:00:00` 的损坏视频；所有标签页（`PHOTOS`、`VIDEOS`、`MUSICS`、`DOCUMENTS`、`OTHERS`、`ALL FILES`）右键菜单均提供一键 **自动去重 (Auto Dedupe)**，基于 Telegram 服务端媒体 ID 哈希及视频大小+时长匹配瞬时去重。
- **人性化可视化界面与安全退出：** 内置 **帮助 (Help)** 分步指南、居中验证码/2FA 弹窗、智能 **暂停 ↔ 继续** 与 **停止** 控制按钮、**English / 中文** 实时切换，以及保留 `API ID` 和 `API Hash` 的安全 **退出登录 (Sign Out)**。