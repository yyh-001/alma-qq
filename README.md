# alma-qq

[Alma](https://alma.now) 的 **QQ 官方机器人** 原生通道插件（基于 QQ Bot API v2 + Alma Channels API）。

- **官方通道，不封号**：直连腾讯 QQ 开放平台官方 Bot API v2，无需 NapCat / OneBot / 挂机客户端。
- **扫码一键绑定**：内置 QQ 开放平台官方扫码快捷绑定（`q.qq.com/lite` + AES-256-GCM 解密），免去手动建应用和抄密钥，同时支持手动填写 `AppID / ClientSecret`（加密存储于 Alma Secrets）。
- **原生 Channels API 集成**：原生支持 `alma send`、`alma cron --deliver-to`、`/new` 重开会话、多 Bot 绑定、`Settings → Channels → Plugins` 白名单与 `This is me` 身份授权。
- **双向全媒体 & 零 Python 依赖**：支持私聊 / 群聊 @ 的双向文字、图片、视频、文件与语音消息；语音基于纯 WASM `silk-wasm` 实现 SILK v3 ↔ WAV 编解码（收语音与发 WAV 零外部依赖；发送 MP3/OGG/M4A 时可选自动调用系统 `ffmpeg` 转码）。
- **防超限与输入提示**：自动控制单聊/群聊被动回复分段数，私聊收到消息时自动发送「对方正在输入...」提示。

## 安装

### 方式一：克隆到 Alma 插件目录（推荐）

```bash
git clone https://github.com/yyh-001/alma-qq.git ~/.config/alma/plugins/alma-qq
cd ~/.config/alma/plugins/alma-qq
bun install   # 或 npm install
```

重启或刷新 Alma 插件后，在「设置 → 插件」中启用 **QQ 官方机器人**。

## 快速上手（2 步完成）

### 1. 扫码一键绑定（或手动配置）

- 在 Alma 按 `Ctrl+K`（macOS 为 `Cmd+K`）搜索并运行 **`QQ：扫码一键绑定机器人`**，或点击聊天框右下角状态栏的 `QQ: 未配置`；
- 用手机 QQ 扫描侧栏二维码并确认，插件会自动解密保存 `AppID` 与 `ClientSecret` 并连接 QQ 网关。
- （可选）如果你已在 [QQ 开放平台](https://q.qq.com) 手动创建过机器人，可运行 **`QQ：手动设置 AppID / ClientSecret`** 填入。

### 2. 在 Alma 授权会话

1. 在手机 QQ 给你的机器人随便发一条消息（例如 `你好`）；
2. 打开 Alma 的 **设置 → 通道 → 插件 → QQ 官方机器人**；
3. 找到刚出现的会话点 **允许**，私聊勾选 **`This is me`**（这样机器人才能使用你的记忆与工具）。

## CLI 与定时任务直推

授权完成后，即可像原生微信/Telegram 通道一样在命令行和定时任务中直接推送：

```bash
# 查看已授权的 QQ 通道地址
alma send chats

# 主动发文字 / 图片 / 语音 / 文件
alma send text --chat plugin:alma-qq:qq/<your_openid> "早安，构建已完成"
alma send photo --chat plugin:alma-qq:qq/<your_openid> ./chart.png "今日数据"
alma send voice --chat plugin:alma-qq:qq/<your_openid> ./hello.wav

# 定时任务原生直推到 QQ
alma cron add "每日提醒" cron "0 9 * * *" --prompt "提醒我查看日程" --deliver-to plugin:alma-qq:qq/<your_openid>
```

## 权限说明

- `channels:register`：注册为 Alma 原生消息通道
- `ui:webview` / `commands:register` / `statusbar` / `notifications`：提供扫码绑定面板、快捷命令与连接状态栏
- `network:fetch`：连接 QQ 开放平台扫码绑定、OAuth2 鉴权与 Bot API v2
- `process:spawn` / `filesystem:read` / `filesystem:write`：仅在发送非 WAV 音频（如 MP3/OGG）时调用系统 `ffmpeg` 做临时转码

## 本地测试

```bash
npm test
```

## License

MIT
