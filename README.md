# Hexini Cast · 河西尼投屏

> Cast photos and videos from your phone and local-network shares to a big screen or TV, in their original aspect ratio.
> 把手机里、局域网共享里的照片和视频投到大屏或电视，按原始比例欣赏高清画面。

- Current version / 当前版本：`1.11.300`（versionCode `351`）
- Minimum OS / 最低系统：Android 10（API 29）及以上 / and above
- UI / 界面：English / 中文 bilingual, light & dark follow system / 浅色、深色跟随系统
- Status / 状态：Personal hobby project; **source code is not public yet. This repo only distributes the APK; All Rights Reserved.** 个人业余作品，**源码暂不公开，本仓库仅提供 APK 下载，保留所有权利**。

> In my spare time, out of a love for design, photography and programming, I built this casting app with AI. Thanks for checking this out; feel free to reach out with any feedback.
> 闲暇之余，出于对设计、摄影、编程的爱好，我借助 AI 做了这款投屏轮播小工具。谢谢你愿意点开看看，有问题或建议欢迎随时联系～

[English](#english) · [中文](#中文)

## English

### Features

- **Multiple casting channels**: direct playback in a standalone window on an external display (HDMI / wired display), system wireless-display mirroring, and local-network DLNA push.
- **Multiple file sources**: local gallery / file picker; SMB shared folders on your computer (streamed on demand, no full download).
- **Playback queue**: multi-select to queue, play sequentially, optional loop mode, adjustable image dwell time (3 / 5 / 10 s or custom); the inline video bar supports pause / stop / seek.
- **External-display output**: a standalone `Presentation` window on the secondary screen renders 1:1 at the panel's physical resolution; photos are rotated per EXIF and never stretched.
- **Direct video decoding**: `MediaExtractor + MediaCodec` output to a `SurfaceView` keeps the source's original resolution; portrait sources are rotated, not squashed.
- **mkv / AC3 fallback**: a minimal built-in Matroska demuxer feeds AC3 / EAC3 tracks to the system decoder; used when the system extractor drops audio, falling back to the system player if it fails.
- **DLNA push**: SSDP scans TVs / boxes on the LAN; a local HTTP service registers files and pushes them over AVTransport with on-demand streaming.

### Casting channels

| Channel | Source | Notes |
| --- | --- | --- |
| External / wired display | App plays back directly in a window on the secondary screen | Output at the panel's real resolution — a 4K panel gets 3840×2160, no downscaling |
| Wireless display | System screen mirroring | The system mirrors the whole screen; there is usually no dedicated audio track, so sound may come from the phone speaker |
| Local-network DLNA | File URL pushed to the TV | The TV fetches and decodes the stream itself; photos / videos only, no screen mirroring, aspect ratio decided by the TV |

### Requirements

- Phone and TV / big screen on the same Wi-Fi LAN (DLNA / SMB).
- Grant photo, video and LAN access on first launch; for long playlists, allow background activity and disable battery optimization.

### Download & install

The APK is published on the repository's [Releases](https://github.com/ccee2000/hexini-cast/releases) page:

1. Download the latest `HexiniCast-1.11.300.apk` from Releases (signed with the author's own release key; if you previously installed a debug build, uninstall it first — later builds signed with the same key can be installed as an update).
2. Allow "unknown sources / install unknown apps" when prompted.
3. Grant photo, video and LAN access on first launch.

> Source code is not provided in this repository. For source or secondary development, please contact the author.

### Screenshots

| Light mode | Dark mode |
| --- | --- |
| ![Main - light](docs/screenshots/screenshot_main_light_en.png) | ![Main - dark](docs/screenshots/screenshot_main_dark_en.png) |
| ![Queue - light](docs/screenshots/screenshot_queue_light_en.png) | ![Queue - dark](docs/screenshots/screenshot_queue_dark_en.png) |

### Known limitations

- On some devices the system file picker's "Videos" category keeps spinning; switch to "All" (list view) or use the in-app media list.
- Dolby Vision profile 5 (IPT) sources pushed to the HEVC base layer may look off-color; profile 8 decodes correctly.
- Whether a DLNA device advances to the next item automatically depends on whether the TV / box supports the relevant AVTransport commands.
- In desktop (2560×1440) mode the window follows the desktop size; the picture scales proportionally without distortion.
- High-bitrate sources may buffer insufficiently, stall, or fail to start on some older devices when streamed directly over SMB (observed on some ColorOS-based devices; the higher the bitrate, the more likely it happens; stronger devices on the same Wi-Fi work fine). On such devices, save the video to local storage first.
- Some devices do not register AC3 / E-AC3 / DTS audio decoders, so those tracks may play silently (the picture is unaffected); common codecs such as AAC / MP3 / Opus / FLAC work normally.

### Third-party components

The APK bundles the following open-source components, distributed under their own licenses:

- [AndroidX](https://developer.android.com/jetpack/androidx), [Material Components for Android](https://github.com/material-components-android) — Apache-2.0.
- [jcifs-ng](https://github.com/AgNO3/jcifs-ng) `2.1.10` (`eu.agno3.jcifs:jcifs-ng`) — SMB2/SMB3 client, **LGPL-2.1-or-later**; see that project for license text and source.

### Disclaimer

This is a personal hobby project provided "AS IS", without any express or implied warranty. Users bear the risks arising from its use.

### About the author

In my spare time, out of a love for design, photography and programming, I built this casting app with AI. It casts photos and videos from your phone or local network to a big screen or TV, so you can enjoy them in their true aspect ratio.

Thanks for checking this out. Feel free to reach out with any feedback.

- Author: Hexini (Coolapk)
- Email: ccee2000@qq.com
- GitHub: github.com/ccee2000/hexini-cast
- © 2026 Hexini. All Rights Reserved.

## 中文

### 功能一览

- **多条投屏链路**：外接屏（HDMI / 有线显示）独立窗口直解、系统无线显示镜像、局域网 DLNA 推送。
- **多种文件来源**：本机相册 / 文件选择器；电脑 SMB 共享文件夹（边读边播，不整片下载）。
- **播放队列**：多选入队、依次连播、可勾选轮播、图片停留时长可调（3 / 5 / 10 秒或自定义）；视频内联控制条支持暂停 / 停止 / 进度拖动。
- **外接屏直出**：在副屏开 `Presentation` 独立窗口，按大屏物理分辨率 1:1 输出，图片解码后按 EXIF 摆正，不拉伸。
- **视频直解**：`MediaExtractor + MediaCodec` 解到 `SurfaceView`，保持片源原始分辨率；竖拍片源只转不拉。
- **mkv / AC3 兜底**：自带极简 Matroska 解封装，配合系统解码器解 AC3 / EAC3 音轨；系统解封装器丢音轨时走这条链路，失败再回退系统播放器。
- **DLNA 推送**：SSDP 扫描局域网电视 / 盒子，本地 HTTP 服务登记文件并通过 AVTransport 推送，支持按需拉流。

### 三条投屏链路

| 链路 | 画面来源 | 说明 |
| --- | --- | --- |
| 外接屏 / 有线显示 | App 在副屏独立窗口直解 | 按大屏真实分辨率输出，4K 屏即 3840×2160，不等比压缩 |
| 无线显示 | 系统无线投屏镜像 | 系统侧投整屏；通常无独立音频通道，声音可能从手机外放 |
| 局域网 DLNA | 推送文件地址给电视 | 由电视自己拉流解码；只能播图片 / 视频，不能镜像画面，比例由电视决定 |

### 系统要求

- 手机与电视 / 大屏处于同一 Wi-Fi 局域网（DLNA / SMB 场景）。
- 首次使用按提示允许相册、视频、局域网访问权限；长时间连播建议允许后台运行、关闭电池优化。

### 下载安装

APK 发布在本仓库的 [Releases](https://github.com/ccee2000/hexini-cast/releases) 页面：

1. 在 Releases 中下载最新版 `HexiniCast-1.11.300.apk`（使用作者自有 release 密钥签名；若此前装过 debug 调试包，需先卸载旧包再安装，之后同一密钥签名的新版本可直接覆盖升级）。
2. 安装时按系统提示允许「未知来源 / 安装未知应用」。
3. 首次进入按提示授权相册、视频与局域网访问。

> 本仓库不提供源码；如需源码或二次开发，请联系作者。

### 截图

| 浅色模式 | 深色模式 |
| --- | --- |
| ![主界面-浅色](docs/screenshots/screenshot_main_light.png) | ![主界面-深色](docs/screenshots/screenshot_main_dark.png) |
| ![队列-浅色](docs/screenshots/screenshot_queue_light.png) | ![队列-深色](docs/screenshots/screenshot_queue_dark.png) |

### 已知限制

- 部分机型系统文件选择器的「视频」分类一直转圈，属系统侧问题；切「全部」分类（列表视图）即可，或直接用 App 内媒体列表。
- 杜比视界 profile 5（IPT 色彩）片源强走 HEVC 基础层会偏色，profile 8 解码正确。
- DLNA 设备能否自动切下一条，取决于电视 / 盒子是否支持相应 AVTransport 指令。
- 电脑模式（2560×1440 桌面）下窗口尺寸跟随桌面，画面等比缩放，不变形。
- 高码率片在部分旧机型上经局域网 SMB 直读可能缓冲不足、起播卡顿或黑屏（实测部分 ColorOS 机型，码率越高越明显；同一 Wi-Fi 下较强机型正常）。这类片建议先存到手机本地再播放。
- 部分机型系统未注册 AC3 / E-AC3 / DTS 音频解码器，对应音轨可能无声（画面不受影响）；AAC / MP3 / Opus / FLAC 等常见编码正常。

### 第三方组件

APK 内打包了以下开源组件，按其各自许可证发布：

- [AndroidX](https://developer.android.com/jetpack/androidx)、[Material Components for Android](https://github.com/material-components/material-components-android) — Apache-2.0。
- [jcifs-ng](https://github.com/AgNO3/jcifs-ng) `2.1.10`（`eu.agno3.jcifs:jcifs-ng`）— SMB2/SMB3 客户端，**LGPL-2.1-or-later**，许可证文本与源码见该项目地址。

### 免责声明

本项目为个人业余作品，按「现状（AS IS）」提供，不附带任何明示或暗示的担保；使用中产生的风险由使用者自行承担。

### 关于作者

闲暇之余，出于对设计、摄影、编程的爱好，我借助 AI 做了这款投屏轮播小工具。它把手机和局域网里的照片和视频投到大屏或电视上，按真实比例欣赏高清画面。

谢谢你愿意点开看看，有问题或建议欢迎随时联系～

- 作者：河西尼（酷安）
- 邮箱：ccee2000@qq.com
- GitHub：github.com/ccee2000/hexini-cast
- © 2026 河西尼　保留所有权利
