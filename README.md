<h1 align="center">Memotune · 记得听歌APP</h1>

<p align="center">
  一款轻量、简洁、本地优先的 Android 音乐播放器
  <br>
  A lightweight, local-first music player for Android.
</p>

<p align="center">
  <a href="https://github.com/Jidedaizhijin/Memotune/releases/latest">
    <img src="https://img.shields.io/github/v/release/Jidedaizhijin/Memotune?label=Release&color=6750A4" alt="Latest release">
  </a>
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84" alt="Android 8.0+">
  <a href="https://github.com/Jidedaizhijin/Memotune/releases">
    <img src="https://img.shields.io/github/downloads/Jidedaizhijin/Memotune/total?label=Downloads&color=6750A4" alt="Total downloads">
  </a>
</p>

<p align="center">
  <a href="https://github.com/Jidedaizhijin/Memotune/releases/latest"><b>下载 / Download</b></a>
  &nbsp; · &nbsp;
  <a href="#中文">中文</a>
  &nbsp; · &nbsp;
  <a href="#english">English</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Jidedaizhijin/Memotune/issues">反馈 / Feedback</a>
</p>

<p align="center">
  <a href="screenshots/home.jpg"><img src="screenshots/home.jpg" width="23%" alt="Library"></a>
  <a href="screenshots/player.jpg"><img src="screenshots/player.jpg" width="23%" alt="Now Playing"></a>
  <a href="screenshots/lyrics.jpg"><img src="screenshots/lyrics.jpg" width="23%" alt="Lyrics"></a>
  <a href="screenshots/settings.jpg"><img src="screenshots/settings.jpg" width="23%" alt="Settings"></a>
</p>

## 中文

Memotune（记得听歌）是一款以本地音乐为核心的 Android 音乐播放器，致力于提供轻量、自然且连贯的音乐体验。

从最近播放接着听上次的歌，左右滑动迷你播放栏切换歌曲，上滑展开播放页。封面、歌词、壁纸与动态色彩自然地融入同一个界面。

无需注册账号，也无需配置任何在线服务，即可享受本地音乐。

### 下载与安装

支持 Android 8.0 及以上版本。

前往 [Releases](https://github.com/Jidedaizhijin/Memotune/releases)，在 Assets 中下载对应的 APK 文件。

首次启动时，允许访问本地音频文件即可开始使用。

### 1.1.0 Preview

> 一个歌单，四种来源。

1.1.0 正在探索统一的音乐管理与播放体验，将本地音乐、WebDAV、网易云音乐与 QQ 音乐整合至同一个音乐库，同时保留轻量、本地优先的设计理念。

- **统一歌单**：将不同来源的歌曲加入同一个自建歌单。
- **音乐来源切换**：点击蝴蝶图标或个人头像，在本地、网易云音乐与 QQ 音乐之间切换。
- **账号状态**：通过头像亮度及 N / Q 标识直观区分音乐平台与登录状态。
- **在线音乐**：支持在线搜索、歌曲封面、歌词及个人歌单读取。
- **歌单管理**：支持自定义歌单名称、封面与排列顺序。
- **最近播放**：持续记录播放历史，在当前使用过程中保持轮播卡片稳定，重新启动应用后更新。
- **液态玻璃**：顶部导航与迷你播放栏采用液态玻璃效果，让壁纸与界面自然融合。
- **AI 陪伴**：通过歌曲菜单按需调用已配置的 AI 服务，为正在播放的音乐写一句话。

在线音乐功能可在「设置 → 实验室」中开启。

目前网易云音乐的登录、歌单读取与播放已完成阶段性验证，QQ 音乐仍在完善中。

第三方平台歌单为只读模式，收藏操作仅影响 MemoTune 本地收藏。歌曲播放权限取决于对应平台及登录账号。

预览版与正式版可以同时安装，收藏、歌单、播放历史及设置各自独立。

### 音乐库与播放

- 支持系统媒体库扫描、深度扫描及指定文件夹扫描。
- 支持 MP3、FLAC、MP4 等常见媒体格式。
- 支持歌曲排序、多选、收藏、隐藏与自建歌单。
- 支持播放队列管理及播放模式记忆。
- 支持顺序播放、列表循环、单曲循环与随机播放。
- 恢复上次播放的歌曲及播放进度。
- 切歌与暂停时的音量平滑过渡。
- 后台播放、定时关闭及系统媒体控件。
- 支持蓝牙耳机与车载媒体控制。
- 连接个人 WebDAV 服务器，按文件夹浏览并播放音乐。

### 歌词体验

- 自动读取内嵌歌词及同名 LRC 文件。
- 支持在线歌词搜索与手动导入。
- 支持 TTML、双语歌词及逐字高亮。
- 流动式歌词布局与平滑滚动动画。
- 横屏模式下，封面与歌词并排显示。
- 支持桌面悬浮歌词及系统媒体控件歌词。
- 支持将歌词写入兼容的音频文件。

部分系统歌词显示效果因设备及系统版本而异。

### 界面与个性化

- 液态玻璃顶部导航与迷你播放栏。
- 根据专辑封面动态提取界面色彩。
- 支持自定义首页壁纸及歌曲封面。
- 支持内嵌或同名动图、视频作为动态封面。
- 支持日间模式与夜间模式。
- 柔和的页面过渡、弹性滚动及边缘渐隐效果。
- 左右滑动迷你播放栏切歌，上滑展开播放页。
- 统一的歌单布局、弹窗与操作菜单。

液态玻璃及部分视觉效果可能因 Android 版本和设备性能而有所不同。

### AI 与在线服务

AI、WebDAV 和在线音乐均为可选功能。

用户可以配置自己的 AI 服务，也可以关闭在线功能，将 MemoTune 作为一个纯粹的本地音乐播放器使用。

本地音乐播放无需注册 MemoTune 账号。

---

## English

MemoTune is a lightweight, local-first music player for Android, designed to provide a natural and seamless listening experience.

Pick up where you left off in Recently Played. Swipe left or right on the mini player to change tracks, or swipe up to open Now Playing. Album artwork, lyrics, wallpapers and dynamic colors come together in a unified interface.

Enjoy your local music without creating an account or configuring any online services.

### Download & Installation

Requires Android 8.0 or later.

Visit [Releases](https://github.com/Jidedaizhijin/Memotune/releases) and download the appropriate APK from Assets.

Grant access to local audio files on first launch to start building your music library.

### 1.1.0 Preview

> One playlist, four sources.

Version 1.1.0 explores a unified music experience, bringing together local music, WebDAV, NetEase Cloud Music and QQ Music while maintaining MemoTune's lightweight, local-first approach.

- **Unified playlists:** Combine tracks from different sources in a single custom playlist.
- **Source switching:** Tap the butterfly icon or your profile picture to switch between local music, NetEase Cloud Music and QQ Music.
- **Account status:** Profile brightness and N / Q badges indicate the selected service and sign-in status.
- **Online music:** Search for tracks, artwork and lyrics, and access personal playlists.
- **Playlist management:** Customize playlist names, covers and order.
- **Recently played:** Listening history is recorded continuously, while carousel selections remain stable during use and refresh when the app is relaunched.
- **Liquid glass:** The top navigation and mini player blend naturally with your wallpaper through translucent glass effects.
- **AI companion:** Ask your configured AI service to write a short note about the current track from the track menu.

Online music features can be enabled in Settings → Labs.

NetEase Cloud Music sign-in, playlist access and playback have undergone initial testing. QQ Music integration is still under development.

Third-party playlists are read-only. Favorite actions affect only your local MemoTune favorites. Playback availability depends on each music service and your account permissions.

The preview and stable versions can be installed side by side, with independent favorites, playlists, listening history and settings.

### Library & Playback

- Scan audio through the system media library, deep scanning or selected folders.
- Support common media formats including MP3, FLAC and MP4.
- Organize tracks with sorting, multi-selection, favorites, hidden tracks and custom playlists.
- Manage the playback queue and retain preferred playback modes.
- Sequential playback, repeat all, repeat one and shuffle.
- Restore the last track and playback position.
- Smooth volume transitions when skipping or pausing.
- Background playback, sleep timer and Android media controls.
- Bluetooth headphones and in-car media controls.
- Browse and stream music directly from your own WebDAV server.

### Lyrics

- Automatically read embedded lyrics and matching LRC files.
- Online lyrics search and manual import.
- TTML, synchronized bilingual lyrics and word-level highlighting.
- Flowing lyrics with smooth scrolling animations.
- Side-by-side artwork and lyrics in landscape mode.
- Floating lyrics and lyrics in Android media controls.
- Write lyrics into compatible audio files.

System-level lyrics support varies by device and Android version.

### Design & Personalization

- Liquid glass navigation and mini player.
- Dynamic interface colors extracted from album artwork.
- Custom home screen wallpapers and cover art.
- Animated artwork from embedded or matching animation and video files.
- Light and dark modes.
- Smooth page transitions, elastic scrolling and edge fading.
- Swipe the mini player to change tracks or open Now Playing.
- Consistent playlist layouts, dialogs and menus.

Liquid glass and certain visual effects may vary depending on the Android version and device capabilities.

### AI & Online Services

AI, WebDAV and online music services are optional.

Configure your own AI provider, or disable online features and enjoy MemoTune as a purely local music player.

No MemoTune account is required for local playback.

---

## Development

<p>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/Media3-3DDC84?logo=android&logoColor=white" alt="AndroidX Media3">
</p>

| 模块 · Component | 技术 · Technology |
| :--- | :--- |
| 应用代码 · App code | Kotlin |
| 用户界面 · UI | Jetpack Compose · Material 3 |
| 音频播放 · Playback | AndroidX Media3 · ExoPlayer |
| 系统控制 · System integration | MediaSession · Android Foreground Service |
| 云端音乐库 · Remote library | WebDAV |
| 网络通信 · Networking | OkHttp |
| Android SDK | minSdk 26 · targetSdk 36 · compileSdk 37 |

本仓库保留的是早期源码。上表对应 1.1.0 预览版的技术配置。最新已发布版本及安装包请参阅 Releases。

This repository contains an earlier source snapshot. The table above describes the 1.1.0 preview. Visit Releases for published versions and APK files.

## Acknowledgements · 鸣谢

感谢以下项目及开发者为 MemoTune 的开发提供灵感与技术参考。

Special thanks to the following projects and developers for their inspiration and technical references.

| 项目 · Project | 鸣谢 · Contribution |
| :--- | :--- |
| 简音 · @谦谦TWT | 在线音乐功能参考 · Online music integration |
| [AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) | 液态玻璃效果 · Liquid glass effects |
| [Olbyine Music](https://github.com/Huliang2597/olbyine-music) | 在线音乐与播放会话参考 · Online music and playback sessions |
| CurrentMusicX | 多平台音乐服务参考 · Multi-platform music integration |
| [NeteaseCloudMusicApi](https://github.com/Binaryify/NeteaseCloudMusicApi) | 网易云音乐接口参考 · NetEase Cloud Music API |
| [NeteaseCloudMusicApi Enhanced](https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced) | 网易云音乐接口增强实现参考 · Enhanced API implementation |

第三方依赖及其开源许可可在应用内的「关于 → 开源许可」中查看。

Third-party dependencies and their open-source licenses are available in the app under About → Open-source licenses.

## Feedback · 问题反馈

如果你在使用过程中遇到问题，或有任何功能建议，欢迎通过 [GitHub Issues](https://github.com/Jidedaizhijin/Memotune/issues) 提交反馈。

Bug reports and feature suggestions are welcome through GitHub Issues.

提交问题时，建议附上应用版本、设备型号、Android 版本及问题复现步骤。

When reporting an issue, please include the app version, device model, Android version and steps to reproduce.

---

<p align="center">
  <b>今天也要记得听歌。</b>
  <br>
  Don't forget to listen to music today.
</p>
