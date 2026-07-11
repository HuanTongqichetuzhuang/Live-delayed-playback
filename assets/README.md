# 项目 LOGO

项目仅使用单一 LOGO 文件，统一应用于所有场景。

## 文件结构

```
直播视频延迟播放开发版/
├── logo.png                    ← 项目主 LOGO（根目录，文档/封面用）
├── assets/logo.png             ← 源文件（扩展图标引用此路径）
└── web/logo.png                ← 前端页面用
```

## 设计理念

- **▶ 播放三角形**：代表直播/视频流播放
- **⏰ 时钟圈**：代表延迟/时间倒流
- 两者融合暗示「直播+延迟」的功能

## 搭配色系

- 蓝色三角：`#00B4D8` — 科技、动感
- 灰色圆环 + 指针：`#2C3E50` — 沉稳、专业
- 背景：透明

## 转换为 Windows 图标

如需 `.ico` 格式用于文件关联：
```
在线：https://convertio.co/zh/png-ico/
命令行（需 ImageMagick）：
magick convert assets/logo.png -resize 256x256 icon.ico
```
