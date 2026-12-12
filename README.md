# Hexini Cast · 河西尼投屏

把手机里、局域网共享里的照片和视频投到大屏或电视，按原始比例欣赏高清画面。

- 当前版本：`1.11.300`（versionCode `351`）
- 最低系统：Android 10（API 29）及以上
- 界面：中文 / English 双语，浅色 / 深色跟随系统
- 状态：个人业余作品，**源码暂不公开，本仓库仅提供 APK 下载，保留所有权利（All Rights Reserved）**

## 功能一览

- **多条投屏链路**：外接屏（HDMI / 有线显示）独立窗口直解、系统无线显示镜像、局域网 DLNA 推送。
- **多种文件来源**：本机相册 / 文件选择器；电脑 SMB 共享文件夹（边读边播，不整片下载）。
- **播放队列**：多选入队、依次连播、可勾选轮播、图片停留时长可调（3 / 5 / 10 秒或自定义）；视频内联控制条支持暂停 / 停止 / 进度拖动。
- **外接屏直出**：在副屏开 `Presentation` 独立窗口，按大屏物理分辨率 1:1 输出，图片解码后按 EXIF 摆正，不拉伸。
- **视频直解**：`MediaExtractor + MediaCodec` 解到 `SurfaceView`，保持片源原始分辨率；竖拍片源只转不拉。
- **mkv / AC3 兜底**：自带极简 Matroska 解封装，配合系统解码器解 AC3 / EAC3 音轨；系统解封装器丢音轨时走这条链路，失败再回退系统播放器。
- **DLNA 推送**：SSDP 扫描局域网电视 / 盒子，本地 HTTP 服务登记文件并通过 AVTransport 推送，支持按需拉流。

## 三条投屏链路

| 链路 | 画面来源 | 说明 |
| --- | --- | --- |
| 外接屏 / 有线显示 | App 在副屏独立窗口直解 | 按大屏真实分辨率输出，4K 屏即 3840×2160，不等比压缩 |
| 无线显示 | 系统无线投屏镜像 | 系统侧投整屏；通常无独立音频通道，声音可能从手机外放 |
| 局域网 DLNA | 推送文件地址给电视 | 由电视自己拉流解码；只能播图片 / 视频，不能镜像画面，比例由电视决定 |

## 系统要求

- 手机与电视 / 大屏处于同一 Wi-Fi 局域网（DLNA / SMB 场景）。
- 首次使用按提示允许相册、视频、局域网访问权限；长时间连播建议允许后台运行、关闭电池优化。

## 下载安装

APK 发布在本仓库的 [Releases](releases) 页面（发布时替换为实际仓库地址）：

1. 在 Releases 中下载最新版 `HexiniCast-1.11.300.apk`（当前为调试签名包，正式版将换成签名 Release 包）。
2. 安装时按系统提示允许「未知来源 / 安装未知应用」。
3. 首次进入按提示授权相册、视频与局域网访问。

> 本仓库不提供源码；如需源码或二次开发，请联系作者。

## 截图

| 浅色模式 | 深色模式 |
| --- | --- |
| ![主界面-浅色](docs/screenshots/screenshot_main_light.png) | ![主界面-深色](docs/screenshots/screenshot_main_dark.png) |
| ![队列-浅色](docs/screenshots/screenshot_queue_light.png) | ![队列-深色](docs/screenshots/screenshot_queue_dark.png) |

## 已知限制

- 部分机型系统文件选择器的「视频」分类一直转圈，属系统侧问题；切「全部」分类（列表视图）即可，或直接用 App 内媒体列表。
- 杜比视界 profile 5（IPT 色彩）片源强走 HEVC 基础层会偏色，profile 8 解码正确。
- DLNA 设备能否自动切下一条，取决于电视 / 盒子是否支持相应 AVTransport 指令。
- 电脑模式（2560×1440 桌面）下窗口尺寸跟随桌面，画面等比缩放，不变形。

## 第三方组件

APK 内打包了以下开源组件，按其各自许可证发布：

- [AndroidX](https://developer.android.com/jetpack/androidx)、[Material Components for Android](https://github.com/material-components/material-components-android) — Apache-2.0。
- [jcifs-ng](https://github.com/AgNO3/jcifs-ng) `2.1.10`（`eu.agno3.jcifs:jcifs-ng`）— SMB2/SMB3 客户端，**LGPL-2.1-or-later**，许可证文本与源码见该项目地址。

## 免责声明

本项目为个人业余作品，按「现状（AS IS）」提供，不附带任何明示或暗示的担保；使用中产生的风险由使用者自行承担。
