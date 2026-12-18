# TG Downloader v1.0 | 极速下载 & 解锁受限内容

[English](README.md) | **简体中文**

基于 Python、CustomTkinter 与 Telethon 构建的高性能桌面端 Telegram 媒体下载器。专为**突破限制下载受保护文件**（支持保存官方 Telegram 客户端禁止下载/转发的频道与群组媒体）以及**大幅提升 Telegram 下载速度**而打造，采用多进程 **Scatter-Gather** 架构、独立 TCP 连接池与限速连接自动轮换技术。

---

## 核心优势

- **解锁受限内容（禁止保存/转发内容）**：只要您的账号有权查看目标频道、群组或帖子，即可直接通过 MTProto 协议（`GetFileRequest`）拉取原始媒体流，轻松下载官方客户端禁用“保存/转发”的图片、视频、文档与音频。
- **Telegram 下载极速加速**：突破官方单连接限速瓶颈，将文件切分为 2 MB 分片并通过多进程 + 多条并发 TCP 连接同步下载，结合 `cryptg` 硬件级 AES 解密与 `aiofiles` 异步磁盘写入，充分榨干本地网络带宽。

---

## 核心特性

- **MTProto 直连下载受限内容**：支持私有频道、禁止转发/保存频道、邀请链接（`t.me/+...`）、相册组图与评论区附件下载。
- **多进程 Scatter-Gather 引擎**：通过独立子进程（`multiprocessing`）绕过 Python GIL 限制，在多核 CPU 上并行执行 AES 解密与分片下载。
- **多通道 TCP 连接池（`DownloadSenderPool`）**：每个进程建立多条优化参数的 `MTProtoSender` TCP 连接（开启 `TCP_NODELAY` 与 4 MB 接收缓冲区），将 2 MB 文件分片分配至不同连接并发下载。
- **智能测速与连接轮换（Auto-Recycle & Auto-Probe）**：实时监测每条 TCP 连接的 EMA 吞吐速率（`MB/s`）。当单条连接被 Telegram 限速（约 0.5 MB/s）时，自动断开并重建新的 TCP Socket。
- **动态尾部带宽调度**：当批量任务接近尾声、并发文件数减少时，自动将空闲连接预算分配给剩余大文件，消除“99% 拖尾卡顿”。
- **全局 FloodWait 协调网关**：同一进程内的并发分片共享速率限制冷却时间，不消耗重试次数，并在界面实时显示倒计时。
- **原子化断点续传与历史去重**：使用 `.tgdl` 原子写入（`.tmp` + `os.replace`）记录已完成分片，崩溃或手动停止后可无缝续传；自动记录已下载消息 ID，跳过重复任务。
- **智能链接解析与关键词搜索**：
  - 支持公开/私有频道、邀请链接（`t.me/+...`）、单条帖子（`?single` / `@1`）、相册组图以及评论区媒体（`?comment=...`）。
  - 支持组合类型后缀筛选：`@photos`、`@videos`、`@files`、`@audio`（例如 `https://t.me/channel@photos@videos`）。
  - 支持 Unicode 标准化与 `|`（或逻辑）多关键词检索，同时匹配正文、文件名及音频标签。
- **极速元数据去重机制**：
  1. 扫描阶段自动过滤时长为 `00:00:00` 的损坏视频。
  2. 所有标签页（`PHOTOS`、`VIDEOS`、`MUSICS`、`DOCUMENTS`、`OTHERS`、`ALL FILES`）右键菜单均提供一键 **自动去重 (Auto Dedupe)**，基于 Telegram 服务端媒体 ID 哈希及视频大小+时长匹配瞬时去重。
- **人性化可视化界面与安全退出**：
  - 首次启动弹出凭证配置窗口，内置 **帮助 (Help)** 分步图文教程引导申请 `API ID` 与 `API Hash`。
  - 居中显示的验证码/2FA 弹窗、智能 **暂停 ↔ 继续** 与 **停止** 控制按钮、**English / 中文** 实时切换，以及支持保留 `API ID` 和 `API Hash` 的安全 **退出登录 (Sign Out)**。

---

## 下载与安装

### 系统要求
- **Windows 10 / 11（64 位）** — 无需安装 Python 环境。

### 安装步骤
1. 前往 [**Releases**](https://github.com/your-username/your-repo/releases/latest) 页面下载最新的 `.zip` 压缩包（例如 `TG-Downloader-v1.0-win64.zip`）。
2. 将压缩包解压到任意文件夹。
   > **注意：** 请确保 `TG-Downloader-v1.0.exe` 与 `_internal` 文件夹处于同一目录下，切勿单独移动 `.exe` 文件。

---

## 快速开始

1. 访问 [https://my.telegram.org](https://my.telegram.org)，进入 **API development tools** 申请并获取您的 `API ID` 和 `API Hash`。
2. 双击运行 `TG-Downloader-v1.0.exe`。
3. 首次启动会自动弹出 **Telegram API 凭证配置** 窗口：
   - 如不清楚如何获取凭证，可直接点击弹窗中的 **帮助 (Help)** 按钮查看详细分步指南（支持一键跳转 `https://my.telegram.org`）。
   - 填写 `API ID`、`API Hash` 以及带国际区号的手机号码（如有首位 `0` 请去掉，例如 `+8613800138000`）。
   - 点击 **保存并连接**，随后在居中弹窗中输入收到的 Telegram 验证码（如开启两步验证请继续输入 2FA 密码）。
   - 凭证和登录会话将保存在程序目录的 `config.json` 与 `session.txt` 中。点击顶部 **退出登录** 可随时切换账号，同时保留已填好的 `API ID` 与 `API Hash`。

---

## 链接筛选语法示例

| 输入链接格式 | 扫描行为 |
| :--- | :--- |
| `https://t.me/channel` | 扫描频道内全部图片、视频、文档与音频 |
| `https://t.me/channel@videos` | 仅扫描视频 |
| `https://t.me/channel@photos@files` | 仅扫描图片与文档/压缩包 |
| `https://t.me/channel/123` | 扫描第 `123` 号帖子（若为相册则自动展开整组） |
| `https://t.me/channel/123?single` | 仅扫描第 `123` 号单个文件，不展开整组相册 |
| `https://t.me/channel/123?comment=456` | 扫描第 `123` 号帖子下方的指定评论 `456` |

---

## 安全提示

请勿将 `config.json` 或 `session.txt` 上传至任何公开或私有代码仓库。任何获取 `session.txt` 字符串的人均可无需验证码直接登录您的 Telegram 账号。
