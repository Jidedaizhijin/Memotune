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
  <a href="https://github.com/Jidedaizhijin/Memotune/releases">更新日志 / Release notes</a>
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

从「最近播放」接着听上次的歌。左右滑动迷你播放栏切歌，上滑展开播放页，跟着歌词一起唱。

**听本地音乐无需注册。** WebDAV、在线音乐和 AI 陪伴都可以按需开启。

### 下载与安装

支持 **Android 8.0 及以上版本**。打开[最新正式版](https://github.com/Jidedaizhijin/Memotune/releases/latest)，在 **Assets** 中下载并安装 APK。首次打开时，可以允许访问本地音频，也可以在设置中单独指定音乐文件夹。

以后可以在「设置 → 关于 Memotune → 检查更新」中查看新版本。

### 一个歌单，四种来源

手机里的歌、WebDAV 上的无损音轨、网易云音乐和 QQ 音乐里喜欢的歌，都可以放进同一个自建歌单。你可以给歌单取名、换封面，再把常听的歌单排到前面。

| 音乐来源 | 从哪里开始 |
| --- | --- |
| 本地音乐 | 在「设置 → 音乐库 → 音乐来源」选择系统音乐库、指定文件夹或混合扫描。混合扫描时，同一个文件只显示一次。 |
| WebDAV | 在「设置 → 云端」连接自己的服务器，按文件夹浏览和播放。封面和歌词直接从服务器上的同名文件或音频内嵌信息读取。 |
| 网易云音乐、QQ 音乐 | 在「设置 → 实验室 → 在线搜索」开启在线功能。可以搜索和播放歌曲，扫码登录后还能查看自己的平台歌单。 |

点歌单页左侧的来源图标或头像，可在本地、网易云音乐和 QQ 音乐之间切换。搜索页会分别记住各个来源的搜索结果和滚动位置。

> 在线音乐是实验性功能，默认关闭。平台歌单只读，点爱心只会更新 Memotune 本地收藏。可播放的歌曲和音质取决于平台服务与账号权限。

### 音乐库与播放

- 支持 MP3、FLAC、MP4 等常见格式。指定文件夹扫描会包含子目录，也能找到系统音乐库未收录的短音频。
- 按需排序、多选、收藏或隐藏歌曲。隐藏会保留原文件，删除本地音频需要另行确认。
- 从最近播放卡片快速回听，点卡片下方的圆点查看播放历史。
- 管理播放队列，在顺序播放、列表循环、单曲循环和随机播放之间切换。重新打开时可恢复上次的歌曲、进度和播放模式。
- 切歌和暂停时音量平滑过渡。支持后台播放、定时关闭、系统媒体控件、蓝牙耳机和车载控制。

### 歌词与封面

- 自动读取本地音频的内嵌歌词和同名 LRC、TTML 文件。例如，把 `星空.lrc` 和 `星空.flac` 放在同一文件夹即可。支持双语歌词和逐字高亮，具体取决于歌词文件的内容。
- 横屏时并排显示封面和歌词，也可以在桌面悬浮窗或系统媒体控件中查看歌词。
- 自定义首页壁纸和单曲封面，也可以用动图或视频作为动态封面。播放页会根据专辑封面取色。
- 支持浅色和深色主题。顶部导航和迷你播放栏采用液态玻璃效果，可透出壁纸。

系统歌词、动态封面和液态玻璃的显示效果因设备和 Android 版本而异。

### AI 陪伴

在「设置 → AI 助手」配置自己的 AI 服务后，打开歌曲菜单，点「AI 陪伴」，让 AI 为这首歌写一句话。

---

## English

Pick up where you left off in Recently Played. Swipe left or right on the mini player to change tracks, or swipe up to open Now Playing and follow the lyrics.

**Local playback requires no account.** WebDAV, online music and the AI companion are optional.

### Download and install

Memotune runs on **Android 8.0 or later**. Download the APK from **Assets** on the [latest release page](https://github.com/Jidedaizhijin/Memotune/releases/latest) and install it. Grant access to audio files on first launch, or select individual music folders in Settings.

To check for a newer version, go to **Settings → About Memotune → Check for Updates**.

### One playlist, four sources

Mix songs from your phone, lossless tracks from your WebDAV server and favorites from NetEase Cloud Music and QQ Music in one playlist. Give it a name, choose a cover and move the playlists you listen to most to the top.

| Source | Getting started |
| --- | --- |
| Local music | Go to **Settings → Library → Music sources**. Choose the system music library, selected folders or a combined scan. A combined scan lists each file once. |
| WebDAV | Connect your server under **Settings → Cloud** to browse folders and stream music. Memotune reads artwork and lyrics from matching files on your server or from the tracks themselves. |
| NetEase Cloud Music and QQ Music | Turn on **Settings → Experimental Lab → Online Search** to search for and play tracks. Sign in with a QR code to browse your personal playlists. |

Tap the source icon or your profile picture on the Playlists tab to switch between local music, NetEase Cloud Music and QQ Music. In Search, each source keeps its results and scroll position as you switch.

> Online music is experimental and off by default. Playlists on these services are read-only. Tapping the heart updates only your local Memotune favorites. Track availability and audio quality depend on the service and your account permissions.

### Library and playback

- Play MP3, FLAC, MP4 and other common formats. Folder scans include subfolders and can find short tracks that Android hasn't indexed.
- Sort tracks, select multiple songs, add favorites or hide tracks. Hiding a track keeps the file on your device. Deleting a local audio file requires separate confirmation.
- Tap a Recently Played card to listen again, or tap the dots below the cards to see your listening history.
- Manage the queue and switch between sequential playback, repeat all, repeat one and shuffle. Memotune remembers your last track, position and playback mode.
- Enjoy smooth volume transitions when skipping or pausing, background playback and a sleep timer. Control playback from Android, Bluetooth headphones or your car.

### Lyrics and artwork

- Memotune reads embedded lyrics and matching LRC or TTML files. For example, place `Starlight.lrc` next to `Starlight.flac`. Translations and word-by-word highlighting are available when the lyrics include the relevant data.
- View artwork and lyrics side by side in landscape, or follow along in a floating window or Android media controls.
- Set a home screen wallpaper, customize individual track covers or use animations and videos as artwork. Now Playing takes its colors from the cover.
- Choose a light or dark theme. The liquid glass navigation bar and mini player let your wallpaper show through.

Support for system lyrics, animated artwork and liquid glass varies by device and Android version.

### AI companion

Configure your AI provider in **Settings → AI Assistant**, then choose **AI companion** from a track's menu to generate a short note about the song.

---

## 开发 · Development

<p>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/Media3-3DDC84?logo=android&logoColor=white" alt="AndroidX Media3">
</p>

| 模块 · Component | 技术 · Technology |
| :--- | :--- |
| 应用代码 · App code | Kotlin · Java |
| 用户界面 · UI | Jetpack Compose · Material 3 |
| 音频播放 · Playback | AndroidX Media3 · ExoPlayer |
| 系统控制 · System integration | MediaSession · Android Foreground Service |
| 云端音乐库 · Remote library | WebDAV |
| 网络通信 · Networking | OkHttp |
| 最低系统版本 · Minimum Android version | Android 8.0 (API 26) |

本仓库保留的是早期源码，功能可能与当前发行版有所不同。最新安装包和历次更新说明见 [Releases](https://github.com/Jidedaizhijin/Memotune/releases)。

This repository contains an earlier source snapshot. Features may differ from the current release. See [Releases](https://github.com/Jidedaizhijin/Memotune/releases) for APKs and release notes.

## 鸣谢 · Acknowledgements

感谢以下项目及开发者为 Memotune 的开发提供灵感与技术参考。

Special thanks to the following projects and developers for their inspiration and technical references.

| 项目 · Project | 鸣谢 · Contribution |
| :--- | :--- |
| [简音](https://github.com/qianqianhhh2/jianyin) · @谦谦TWT | 在线音乐功能参考 · Online music integration |
| [AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) | 液态玻璃效果 · Liquid glass effects |
| [Olbyine Music](https://github.com/Huliang2597/olbyine-music) | 在线音乐与播放会话参考 · Online music and playback sessions |
| [CurrentMusicX](https://github.com/bileizhen/CurrentMusicX) | 多平台音乐服务参考 · Multi-platform music integration |
| [NeteaseCloudMusicApi](https://github.com/Binaryify/NeteaseCloudMusicApi) | 网易云音乐接口参考 · NetEase Cloud Music API |
| [NeteaseCloudMusicApi Enhanced](https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced) | 网易云音乐接口增强实现参考 · Enhanced API implementation |

第三方依赖及其开源许可可在应用内的「关于 Memotune → 开源许可」中查看。

Third-party dependencies and their open-source licenses are available in the app under **About Memotune → Licenses**.

## 反馈 · Feedback

[官方网站 / Website](https://memotune.app/) · [GitHub Issues](https://github.com/Jidedaizhijin/Memotune/issues)

欢迎提交问题和功能建议。反馈问题时，请附上应用版本、设备型号、Android 版本和复现步骤。

Bug reports and feature requests are welcome. For bugs, please include the app version, device model, Android version and steps to reproduce.

---

<p align="center">
  <b>今天也要记得听歌。</b>
  <br>
  Don't forget to listen to music today.
</p>
