---
title: "安卓装机清单：6 款免费开源的小众 App，用了就回不去"
date: "2026-12-26 22:18"
collection: "安卓软件"
tags: ["安卓", "软件推荐", "开源", "效率工具", "App"]
summary: "手机上广告越来越多，我索性换了一套「开源 + 无广告 + 本地优先」的方案：Olib 看书、Jotsy 和 June 写日记、LocalSend 传文件、MusicFree 听歌、Goodtime 专注。6 款全部免费开源，每款附官网下载地址和真实界面截图。"
---

> 手机里的 App 越装越多，真正每天点开的没几个，弹广告的倒是一个比一个积极。

这两年我挑安卓软件的标准变得很简单：**开源、无广告、数据在自己手里、不强制注册**。按这个标准筛下来，手机里最后留下来的就是下面这 6 款——看电子书、写日记、传文件、听音乐、专注学习各一个，基本覆盖了我每天的手机使用场景。

## 📋 一、先看总览

| App | 一句话定位 | 开源协议 | GitHub Stars | 平台 |
|:------|:------|:----:|:----:|:------|
| Olib | Z-Library 第三方电子书阅读器 | MIT | 1.7k+ | Android |
| Jotsy | 纯本地、离线优先的日记本 | GPL-3.0 | 289+ | Android / Windows / Linux |
| June | 颜值在线的多媒体日记 | GPL-3.0 | 377+ | Android |
| LocalSend | 跨平台局域网互传（AirDrop 替代） | Apache-2.0 | 106k+ | 全平台 |
| MusicFree | 插件化、无广告的音乐播放器 | AGPL-3.0 | 30.5k+ | Android / HarmonyOS |
| Goodtime | 极简番茄钟与专注计时器 | GPL-3.0 | 1.9k+ | Android |

> 全部支持从 GitHub Releases 直接下载 APK，不需要应用商店，也不需要谷歌框架。

## 📚 二、Olib：不挂梯子也能找书的 Z-Library 客户端

Olib 是一个开源的 Z-Library 第三方客户端，目前以 Android 为主，用 Flutter 写成。界面干净、配色清爽，没有广告也没有内购，搜索、下载、阅读在一个 App 里全部搞定。

最有意思的一点是：作者在 README 里写明，这个项目**完全由 AI 辅助构建**——架构、代码、界面、文档都是 AI 参与完成的。从实际体验看，完成度确实不像「个人练手项目」。

**主要功能：**

- 支持按书名、作者、ISBN、关键词搜索，提供多条服务器线路，连不上可以随时切换
- 下载后离线阅读，支持 EPUB 等常见格式，带夜间模式
- 支持多账号切换，界面内置了「图书馆」和「微信读书」等来源标签
- 支持 16 种以上语言，完全免费、无广告、无订阅

![Olib 界面：图书馆、书籍详情和搜索结果](/images/android-olib-shots.webp)

**下载地址：** [github.com/shiyi-0x7f/olib-mobile/releases](https://github.com/shiyi-0x7f/olib-mobile/releases)（最新 v1.8.0，APK 约 105 MB）

> ⚠️ Olib 只提供前端界面，书籍数据来自外部服务，不是任何官方客户端；请仅用于个人学习阅读，支持正版。

## 📝 三、Jotsy：一本只属于你自己的本地日记

想找个日记 App，结果十个有九个要注册账号、要开会员、还要同步到别人的服务器。Jotsy 反着来：**不用登录、没有服务器、没有广告**，日记、照片、录音全存在手机本地。

界面是 Material 3 Expressive 风格，内置 80 种主题色，可以自己调日记卡片和正文字体。

**主要功能：**

- **富文本编辑**：23 种编辑工具，标题、加粗、待办清单、代码块、文字颜色一应俱全，工具栏顺序还能自定义
- **多媒体**：图片、视频、任意附件随手插，录音支持暂停续录、回放可拖波形
- **记录温度**：每篇日记都能记下心情 Emoji、精力值、天气和地点
- **回顾功能很全**：农历与节假日日历、纪念日倒数日、年度热力图、「那年今日」、时间胶囊
- **不怕丢数据**：ZIP 备份、WebDAV 和网盘备份、加密备份，可导出 PDF / EPUB / Word / Markdown，支持从 18 款日记应用导入
- 安卓 7.0 以上可用，另有 Windows 和 Linux 版

![Jotsy 宣传横幅：本地日记、富文本编辑和日历照片视图](/images/android-jotsy-banner.webp)

![Jotsy 界面：编辑页、照片日历和暗色主题](/images/android-jotsy-shots.webp)

**下载地址：** [github.com/CikeSeven/jotsy/releases](https://github.com/CikeSeven/jotsy/releases)（最新 v1.9.0，arm64 安装包约 48 MB）

## 🖊️ 四、June：颜值党的多媒体日记

June 定位是 Google「Pixel Journal」的开源替代品，用 Jetpack Compose + Material 3 Expressive 开发，所以动画和配色都很讲究。和 Jotsy 相比，June 更强调**视觉表达**：能提取照片主色调来给日记卡片配色、能调节可变字体的粗细、斜度和字号。

**主要功能：**

- **多媒体胶囊**：照片、视频、精准位置都能附在日记里，自带全屏查看、EXIF 查看和图片压缩
- **语音录音**：录音时显示实时波形，日记里直接内嵌播放卡片
- **智能整理**：用 Spaces（空间）、@ 人物、# 话题来归类，标签有独立目录
- **配乐与曲库**：可以给日记挂流媒体音乐链接，也能导入本地音频并裁剪
- **地图主题**：矢量地图跟着 Material You 主题自动变色
- **隐私**：100% 离线优先，可选 WebDAV 或 Google Drive 端到端同步；支持生物识别 / PIN / 密码 / 图案应用锁，敏感日记可放进独立保险库
- **迁移方便**：支持从 Day One、Diarium、Daily You、StoryPad 一键导入

![June 宣传横幅](/images/android-june-banner.jpg)

![June 界面：富文本日记、时间线和无广告开源](/images/android-june-shots.webp)

**下载地址：** [github.com/DenserMeerkat/June/releases](https://github.com/DenserMeerkat/June/releases)（最新 v2.4.0，APK 约 35 MB；Google Play 和 F-Droid 也能装）

## 📡 五、LocalSend：不联网、不登录的「安卓版 AirDrop」

LocalSend 已经算开源圈的老熟人了，GitHub 上 10 万+ star。它的原理很朴素：**在同一个 WiFi 下，设备之间直接通过 HTTPS 互传文件**，不经过任何服务器、不需要外网，断网也能用。

电脑给手机传安装包、手机给平板传照片、临时给同事发个文档，我再也没用过微信文件传输助手。

**主要功能：**

- 全平台支持：Android、iOS、Windows、macOS、Linux，甚至 Fire OS
- 传文件、传文件夹、发文字消息都行，速度取决于路由器，跑到几十 MB/s 很轻松
- 传输全程 HTTPS 加密，可以在设置里开启 PIN 码验证或白名单
- 完全免费开源（Apache-2.0），无广告、无追踪、无会员

![LocalSend 界面：手机接收文件、电脑端窗口](/images/android-localsend-shots.webp)

**下载地址：** [localsend.org/zh-CN](https://localsend.org/zh-CN) 或 [GitHub Releases](https://github.com/localsend/localsend/releases)（最新 v1.19.1，安卓包约 45 MB；F-Droid、Google Play 均有上架）

## 🎵 六、MusicFree：插件化的免费音乐播放器

MusicFree 是一个「**播放器本身不带任何音源**」的音乐 App：它只提供播放引擎和界面，搜索、歌单、歌词、播放全部靠**插件**实现。这样做的好处是软件干净、无广告、不绑定平台；代价是第一次使用需要自己装插件。

界面是少见的紫色调，支持浅色 / 深色 / 跟随系统，还能给每套主题单独配背景图和自动取色。

**主要功能：**

- **插件化**：侧边栏「插件管理」里从网络地址或本地文件导入插件；官方示例插件在 GitHub 的 MusicFreePlugins，本文实测可用的插件地址见下方
- **本地音乐**：扫描手机和 SD 卡里的音频（包括 m4b 有声书），按文件夹 / 专辑 / 歌手浏览
- **歌词**：歌词缓存、译文显示、时间偏移、手动搜索关联，安卓端还支持桌面歌词卡和状态栏歌词
- **播放**：自研播放引擎，支持均衡器、定时关闭、播放倍速、失败自动换源
- **多形态适配**：手机、平板、折叠屏、车机横屏都有专门布局
- **备份**：支持导出到本机或 WebDAV，歌单和收藏可追加或替换恢复
- 另外还有 Windows 桌面版 MusicFreeDesktop

![MusicFree 界面：首页、播放页、歌词页和搜索页](/images/android-musicfree-shots.webp)

**下载地址：** [github.com/maotoumao/MusicFree/releases](https://github.com/maotoumao/MusicFree/releases)（最新 v1.0.2，arm64 安装包约 28 MB）

### 🔌 MusicFree 必装插件（实测可用）

> MusicFree 本体不带任何音源，装完软件第一步就是装插件，否则搜索框都是空的。

**安装步骤：**

- **第 1 步**：打开 MusicFree，点左上角菜单打开侧边栏，进入「插件管理」
- **第 2 步**：点右上角「+」，选择「从网络地址安装」
- **第 3 步**：粘贴下面任意一个插件地址并确认，装完返回首页就能搜索和播放了

以下插件来自 GitHub 仓库 [ThomasBy2025/musicfree](https://github.com/ThomasBy2025/musicfree)，其中「网易音乐」是我在安卓上实测可用的，腾讯、酷狗、酷我都由同一作者维护：

| 插件 | 平台 | 版本 | 文件 |
|:--------|:--------|:------|:------|
| 网易音乐（实测可用） | 网易云音乐 | 2025.09.14 | wy.js |
| 腾讯音乐 | QQ 音乐 | 2025.09.13 | tx.js |
| 酷狗音乐 | 酷狗 | 2025.10.01 | kg.js |
| 酷我音乐 | 酷我 | 2025.09.16 | kw.js |

**直接复制下面地址安装：**

```
# 网易云音乐（实测可用）
https://raw.githubusercontent.com/ThomasBy2025/musicfree/refs/heads/main/plugins/wy.js

# QQ 音乐
https://raw.githubusercontent.com/ThomasBy2025/musicfree/refs/heads/main/plugins/tx.js

# 酷狗音乐
https://raw.githubusercontent.com/ThomasBy2025/musicfree/refs/heads/main/plugins/kg.js

# 酷我音乐
https://raw.githubusercontent.com/ThomasBy2025/musicfree/refs/heads/main/plugins/kw.js
```

- 如果 `raw.githubusercontent.com` 在你的网络下打不开，可以去仓库的 [plugins.json](https://github.com/ThomasBy2025/musicfree/blob/main/plugins/plugins.json) 看作者提供的带中转地址
- 部分插件在「插件设置」里有「用户变量」（如网易云 cookie、酷狗 token），不填一般也能搜索和播放免费歌曲；需要登录才能听的内容请按插件说明自己填写
- 插件会随平台接口变化偶尔失效，遇到搜不到歌先检查插件是否有新版本，或者换一个音源插件试试

> ⚠️ 官方提醒：小米、华为、vivo 等**应用市场上的「MusicFree」是套名字和 Logo 的广告软件**，与本项目无关。插件请从可信来源安装，第三方插件产生的版权问题由使用者自行承担。

## 🍅 七、Goodtime：极简但不简陋的番茄钟

备考那段时间试过七八个番茄钟，最后留在我手机里的是 Goodtime。它没有花哨的商城和成就系统，打开就是一个计时器：**极简、无广告、无追踪**，Google Play 上有两万多条评分、4.7 分。

免费版完全够用，部分高级功能（彩色标签、统计可视化、备份导出、屏幕闪光提醒等）需要付费解锁 Premium。

**主要功能：**

- **两种模式**：经典番茄钟（专注 + 短休息 + 长休息）和正计时「心流模式」，累计专注时间换来休息额度
- **手势控制**：滑动就能暂停、跳过或加时，不用找按钮
- **专注保护**：专注期间自动开启勿扰模式
- **详细统计**：累计专注时长、每日目标提醒、自定义一周的起始日
- 支持 20 多种语言，可在 F-Droid 免费下载

![Goodtime 宣传图：深度专注计时、滑动控制和标签管理](/images/android-goodtime-shots.webp)

**下载地址：** [goodtime.tools](https://goodtime.tools/) 或 [GitHub Releases](https://github.com/adrcotfas/goodtime/releases)（最新 v3.3.0；Google Play、F-Droid 均有上架，iOS 版在 TestFlight 公测）

## 🛠️ 八、安装与使用小提示

- 从 GitHub Releases 下载的 APK，首次安装需要在系统设置里允许「安装未知来源应用」
- 优先选 **arm64-v8a** 版本的安装包，绝大多数手机都适用，体积也更小
- 开源软件更新频繁，建议每款都收藏其 GitHub Releases 页面，有新版本手动更新
- 涉及日记的 App（Jotsy、June）**务必设置好备份**，换机前先导出一次再迁移
- Olib 和 MusicFree 依赖第三方数据源或插件，请合法合规使用，不要用于商业传播

## 📌 九、小结

这 6 款 App 有一个共同点：**都不靠广告和会员赚钱，也不把你的数据当商品**。它们可能没有大厂产品那么多功能，但在各自的那一件事上都做得足够好——看书、记录、传输、听歌、专注，正好覆盖一个普通学生或上班族每天最常见的手机需求。

> 工具越简单，生活越清爽。装的 App 少了，真正用起来的时间反而多了。

---

**参考链接：**

- Olib：[github.com/shiyi-0x7f/olib-mobile](https://github.com/shiyi-0x7f/olib-mobile)
- Jotsy：[github.com/CikeSeven/jotsy](https://github.com/CikeSeven/jotsy)
- June：[github.com/DenserMeerkat/June](https://github.com/DenserMeerkat/June)
- LocalSend：[github.com/localsend/localsend](https://github.com/localsend/localsend)
- MusicFree：[github.com/maotoumao/MusicFree](https://github.com/maotoumao/MusicFree)
- Goodtime：[github.com/adrcotfas/goodtime](https://github.com/adrcotfas/goodtime)
