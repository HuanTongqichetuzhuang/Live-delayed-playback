# Live Delayed Playback - 直播延迟播放系统

> 粘贴直播链接 → 自动识别平台 → 延迟任意时长播放

支持 **B站** / **咪咕视频** / **飞速直播** 三大平台，统一接口，一键延迟。

## 功能

- 🔗 **粘贴即用** — 输入直播链接，自动识别平台
- ⏱️ **秒级延迟** — 滑块 10s~30min，精确到5秒
- 📺 **多平台** — B站直播 / 咪咕视频 / 飞速直播 / 直连m3u8
- 🎛️ **直播中调延迟** — 拖动滑块实时生效，无需重载
- 💻 **纯本地** — 无云端依赖，数据不经过第三方

## 快速开始

### 环境要求

- Python 3.9+
- Node.js 20+（咪咕/飞速直播需要）
- FFmpeg（需在 PATH 中）

### 安装

```bash
# 1. 安装 Python 依赖
pip install flask

# 2. 安装 Node 依赖（飞速直播需要 Playwright）
cd scripts
npm install
npx playwright install chromium-headless-shell
cd ..

# 3. 创建运行时目录
mkdir -p hls recordings
```

### 启动

```bash
cd scripts
python server.py
```

浏览器打开 `http://localhost:8090`

### 一键启动 (Windows)

双击 `启动服务.bat`

## 支持的输入格式

| 输入示例 | 自动识别 |
|---------|---------|
| `https://live.bilibili.com/22747736` | B站直播 |
| `22747736` | B站直播 |
| `https://www.miguvideo.com/p/live/120000575503` | 咪咕直播 |
| `https://www.fszb30.com/broadcast/details?room_id=288395848&sport_id=1` | 飞速直播 |
| `http://xxx.com/live.m3u8` | 直连m3u8 |

## 工作原理

```
用户粘贴URL → detect_source() 识别平台
    ├── B站:     urllib → B站API → FLV流 → ffmpeg → HLS
    ├── 咪咕:    Node.js → WASM ddCalcu → m3u8流 → ffmpeg → HLS
    ├── 飞速直播: Playwright → 浏览器抓包 → FLV流 → ffmpeg → HLS
    └── 直连:    直接喂给 ffmpeg → HLS

ffmpeg 转 HLS (900片滑动窗口) → hls.js 前端播放 → 滑块控制延迟
```

延迟通过**服务端生成延迟m3u8**实现：根据滑块值，m3u8 直接从 N 秒前的 TS 分片开始，前端无需任何延迟技巧。

## 项目结构

```
├── 启动服务.bat          # Windows 一键启动
├── docker-compose.yml    # Docker 部署（可选）
├── scripts/
│   ├── server.py         # 主服务 (Flask API + HLS 服务 + 前端)
│   ├── migu_stream.js    # 咪咕视频流解析 (Node.js + WASM)
│   ├── fszb_stream.js    # 飞速直播流解析 (Playwright)
│   └── package.json
├── web/
│   └── index.html        # 前端页面
├── config/
│   └── recorder.json     # 录制器配置
├── nginx/
│   └── default.conf      # Nginx 配置 (Docker 方案)
├── hls/                  # HLS 分片输出 (运行时生成)
└── recordings/           # 录制输出 (运行时生成)
```

## 友链

- ⚽ [足球闹钟 App](https://足球闹钟.top/) — 2026世界杯赛事提醒，覆盖48国104场对决，智能闹钟准时推送

## License

MIT
