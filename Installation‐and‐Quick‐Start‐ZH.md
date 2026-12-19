# 安装与快速开始

[English](Installation-and-Quick-Start) | **简体中文**

## 系统要求

- **Windows 10 / 11（64 位）** — 无需安装 Python 环境。

## 安装步骤

1. 前往仓库的 **Releases** 页面下载最新的 `.zip` 压缩包（例如 `TG-Downloader-v1.0-win64.zip`）。
2. 将压缩包解压到任意文件夹。
   > **注意：** 请确保 `TG-Downloader-v1.0.exe` 与 `_internal` 文件夹处于同一目录下，切勿单独移动 `.exe` 文件。

## 快速开始

1. 访问 [https://my.telegram.org](https://my.telegram.org)，进入 **API development tools** 申请并获取您的 `API ID` 和 `API Hash`。
2. 双击运行 `TG-Downloader-v1.0.exe`。
3. 首次启动会自动弹出 **Telegram API 凭证配置** 窗口：
   - 如不清楚如何获取凭证，可直接点击弹窗中的 **帮助 (Help)** 按钮查看详细分步指南（支持一键跳转 `https://my.telegram.org`）。
   - 填写 `API ID`、`API Hash` 以及带国际区号的手机号码（如有首位 `0` 请去掉，例如 `+8613800138000`）。
   - 点击 **保存并连接**，随后在居中弹窗中输入收到的 Telegram 验证码（如开启两步验证请继续输入 2FA 密码）。
   - 凭证和登录会话将保存在程序目录的 `config.json` 与 `session.txt` 中。点击顶部 **退出登录** 可随时切换账号，同时保留已填好的 `API ID` 与 `API Hash`。