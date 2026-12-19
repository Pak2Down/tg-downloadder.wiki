# 常见问题与故障排除

[English](Troubleshooting-and-FAQ) | **简体中文**

### 解压后无法启动程序
请确保 `TG-Downloader-v1.0.exe` 与 `_internal` 文件夹处于同一目录下，切勿单独移动 `.exe` 文件。

### 下载中断或程序异常退出
重新打开程序并继续任务即可。已完成分片通过 `.tgdl` 原子写入（`.tmp` + `os.replace`）保存，已下载消息 ID 也会自动记录并跳过重复任务。

### 界面出现 FloodWait 倒计时
这是 Telegram 服务端的速率限制。内置的 **全局 FloodWait 协调网关** 会自动协调冷却时间且不消耗分片重试次数，等待倒计时结束即可自动继续。

### 如何安全切换 Telegram 账号
点击顶部 **退出登录 (Sign Out)**，程序仅清除当前登录会话（`session.txt`），同时保留 `config.json` 中已填好的 `API ID` 与 `API Hash`。

### 安全提示
请勿将 `config.json` 或 `session.txt` 上传至任何公开或私有代码仓库。任何获取 `session.txt` 字符串的人均可无需验证码直接登录您的 Telegram 账号。