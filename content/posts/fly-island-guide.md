---
title: "我把灵动岛搬到了 Windows：fly-island 三周使用记，顺手给它挂上学生代金券"
date: "2026-12-26 21:28"
collection: "电脑优化"
tags: ["灵动岛", "fly-island", "Windows", "效率工具", "开源", "Hermes"]
summary: "12 月 4 日装上的 fly-island，现在是我开机自启列表里唯一一个不干活也愿意留着的小东西。这篇写清楚它是什么、我每天真正在用的功能、接 Hermes 时踩的窗口聚焦坑，以及它顶部那排额度环怎么从 WANTOKEN 700 折腾成 CNY 288.46。"
---

# 我把灵动岛搬到了 Windows

> 一个不用我记快捷键的工具，我才会天天用。

起因很朴素：我的屏幕顶部一直是空的。直到 12 月 4 日，我在 GitHub 上刷到一个叫 **fly-island** 的项目——Windows 上的灵动岛，Tauri 2 + React 19，GPL-3.0，装上之后就是屏幕顶部一条小胶囊。

我当时想的是「装个玩玩」，结果三周过去，它成了我开机自启列表里唯一一个不干活也愿意留着的东西。

## 🏝 它是什么

一句话：**需要时展开，用完收起**的状态栏。不用的时候只是一条顶部小胶囊，显示正在跑的 AI 任务、未读消息数、音乐律动、电池和时钟。

![收起态的小胶囊](/images/fly-island-collapsed.png)

基本信息：

| 项 | 值 |
|---|---|
| 项目 | fly-island（GitHub 约 1,400 star / 115 fork） |
| 版本 | 我装的是 v3.6.1，已经自动更新到 v3.7.1 |
| 技术栈 | Tauri 2 + Rust + React 19 |
| 安装包 | 12.6 MB，双击装完，默认开机自启 |
| 常驻内存 | 实测 61 MB（这台 16 GB 的机器上约 0.4%） |
| 数据位置 | `%APPDATA%\com.flyisland.app`，全部在本机 |

功能列表很长：微信/QQ/邮箱消息提醒、AI Agent 会话与审批、音乐播放器与歌词、待办与每日笔记、剪贴板历史、文件中转站、快捷翻译、插件市场、三种质感主题。但真正让我留下来的，是下面这几个每天都会碰的东西。

## 🧩 我每天真正在用的

### AI Agent 会话 + 岛上审批

我平时同时开着 Hermes 桌面端、Codex 和 Claude Code 的终端。以前想知道「哪个跑完了、哪个在等我点允许」，得挨个窗口看。现在岛上直接列出来，并且——**AI 要执行命令时，可以在岛上点「允许」或「拒绝」**。

![岛上的 AI 会话列表和各家的额度环](/images/fly-island-agents.png)

![在岛上批准 Claude Code 的命令](/images/fly-island-approval.png)

额度环也在同一排（就是后面那节折腾的东西）。

### 剪贴板历史

`Ctrl+Shift+V` 呼出来。三周攒了 75 条：63 条文字、12 张图。写文章反复复制路径、截图、代码片段的时候，这个比系统剪贴板好用太多——能搜索、能收藏、能加备注，还能直接拖进别的程序。

![岛上的剪贴板历史](/images/fly-island-clipboard.png)

### 听歌看歌词

正在用的播放器都能控制：封面、进度、切歌、同步歌词。收起时也会显示当前那一句——三周缓存了 533 首歌的歌词。备考的时候放歌单，比开一个网易云窗口要省地方。

![岛上的音乐播放和歌词](/images/fly-island-music.png)

### 待办、每日笔记和计时

随手记一条待办、写每日笔记、看日历、给多个任务同时计时。我的 `Documents\Fly Island` 里已经躺了 6 天的笔记文件，都是些一句话的碎片（「看电影，新的印度电影和去你的岛」这种），但顺手写了就写了。

### 换个样子

三种质感：经典、液态玻璃、磨砂玻璃，各有深浅两套。我用的液态玻璃。

![经典、液态玻璃、磨砂玻璃三种质感](/images/fly-island-styles-zh.png)

其余还有：翻译（中英自动互译，也能接大模型）、文件中转站（拖进去，切窗口再拖出来）、插件市场（我装了「设备电量与音频」插件，切扬声器和耳机用）。

## 🪟 Hermes 接上了，但点会话没反应

fly-island 3.6.1 里内置了对 Hermes 的支持：直接读 `%LOCALAPPDATA%\hermes\state.db`，岛上的会话列表能看到 Hermes 的会话标题、模型、相对时间，运行中还有蓝色脉冲灯。

但有个小问题：**点那一行想切到 Hermes 窗口时，岛上显示橙色提示「没找到对应的窗口」**。

翻了一下它的机制就明白了：Claude Code 和 Codex 是在 `SessionStart` hook 里写一份会话记录（`agent-sessions\<会话id>.json`，含 `provider/sessionId/pid/pidStarted/cwd`），点击时靠这份记录找宿主进程。Hermes 只是被动读数据库，没有这份记录，自然解析不到进程。

修法很土，但有效——写一个 Node 小脚本，每 3 秒给最近 7 天的 Hermes 会话补写这条记录，`pid` 和 `pidStarted` 指向 Hermes 桌面端主窗口进程（桌面端重启后自动改写新 pid，最多留 60 个文件、超 7 天自动清）：

```js
const rows = db.prepare(
  "SELECT id, source, cwd, started_at FROM sessions WHERE last_activity_at > ? ORDER BY last_activity_at DESC LIMIT ?"
).all(since, MAX_FILES);
// 每行 → agent-sessions/<id>.json：{ provider: "hermes", pid, pidStarted, cwd, startedAt }
```

挂上之后日志里是这样的：

```
hermes 20261226 | record=yes, process=hook(3), window=hermes | focused in 35 ms → 返回 true
```

橙色提示消失，点一下就把 Hermes 窗口提到前台，实测 35 毫秒。脚本用 `wscript` 隐藏窗口启动，写进注册表自启，没有黑框。

## 💰 额度环：从 WANTOKEN 700 到 CNY 288.46

这是花时间最多的部分，也最有意思。

### 那个环是怎么工作的

Agent 页顶部一排小圆环，原生支持 Claude、Codex、Kimi、Z Code、Antigravity、DeepSeek、WorkBuddy，以及——**第三方中转站**。中转站有三种适配器（New API 账号、New API token、Sub2API）和一种「自定义」：

| 字段 | 说明 |
|---|---|
| Base URL / 端点路径 | 例：`http://127.0.0.1:17688` + `/balance` |
| remaining / used / total 路径 | 响应 JSON 里取数的路径（支持 `data.balance` 这种点号路径） |
| 认证方式 | `Bearer` 或 `x-api-key`（还非得填一个 key，哪怕本地服务不看） |
| 货币 / 除数 | 环上显示成 `货币 + 数字`，数字 = 值 ÷ 除数 |

换句话说：**只要我能提供一个返回 JSON 的本地接口，就能把自己的额度塞进那排环里。**

### 第一版：免费额度显示成 WANTOKEN 700

我用的 Hermes 主模型走的是阿里云百炼。百炼的「免费额度」是按模型分的 token 数，用官方 CLI 查：

```bash
bl benefit free-tier --all --output json
```

返回 59 个模型、合计 1,047 万 token；其中文本模型 7 个，各 100 万，总共 700 万——正好能塞进额度环。但环上只能显示「货币 + 数字」，没有单位，于是我把货币字段写成 `WANTOKEN`、除数设成 10000，环上就变成了 `WANTOKEN 700`。

![第一版：免费额度挂在额度环上显示为 WANTOKEN 700](/images/fly-island-hermes-panel.png)

### 但是：我要的不是 token，是钱

文章写到一半我去看了一眼阿里云控制台——真正想随时看到的是**学生权益那张 300 元代金券的余额**，当时还剩 291 块左右。

于是开始分叉：

- **先试 API Key**：`sk-` 开头的 key 只能调模型。实测 `compatible-mode/v1/dashboard/billing/*` 返回 404，`/api/v1/quotas` 只给限流（TPM），`token-plan.*.maas.aliyuncs.com` 带这把 key 直接 401。查不到余额。
- **再试控制台登录态**：`bl auth login --console` 浏览器扫码登录后，确实能查免费额度，但要查代金券得走**阿里云费用中心 BSS OpenAPI**（`DescribeCoupon` / `QueryCashCoupons`），那套接口只认 **AccessKey（AK/SK）**。
- **建 AK、授权**：在 RAM 控制台建了个只读子账号，挂上 `AliyunBSSReadOnlyAccess`。第一次调还是 `NotAuthorized`——权限没授权到 Key 对应的那个用户上；改对之后签名通过。

### 最离谱的一个坑：两个阿里云账号

AK 配好之后，接口返回的代金券只有一张：

> 阿里云云工开物学生专属代金券，面值 ¥300，**余额 ¥0.0064**，有效期到 2027-06-21

和截图里那个「余额 ¥288.77、有效期到 2027-08-20」的券对不上。我又按截图里的券号 `909742450959` 单独查了一次——`TotalCount: 0`，查无此券。

最后才醒悟：**千问AI平台（platform.qianwenai.com）登录的是另一个阿里云账号。** 两个账号昵称都是 `nick` 开头，长得几乎一样，但 UID 不同；第一把 AK 是旧账号的（那张券早用完了），有 288 块的是新账号。在千问平台账号下重新建只读 AK（顺带发现阿里云 AccessKey Secret 只在创建时显示一次，忘了保存只能新建一把），再调 `DescribeCoupon`：

```json
{
  "CouponNo": "909742450959",
  "Remark": "阿里云云工开物学生专属代金券",
  "Amount": "300",
  "RemainAmount": "288.4642454119",
  "Status": "AVAILABLE",
  "EndTime": "2027-08-20T14:00Z"
}
```

**对上了。**

### 最后落地的东西

- 本地桥接 `voucher-bridge.js`（Node，无依赖）：每 5 分钟用 AK/SK 签名调一次 `DescribeCoupon`（`Version=2023-09-30`，`Status=AVAILABLE`），把余额合计放 `remaining`、面值合计放 `total`，监听 `127.0.0.1:17688` 的 `/balance`。
- 灵动岛里加一条自定义中转站账号：货币 `CNY`、除数 1、端点 `/balance`。
- 开机自启用 `wscript` 隐藏启动 VBS，不弹黑框。
- 之前那条 `WANTOKEN` 的免费额度环撤掉了——不是不能看，而是现在不需要了。

于是 AI 页顶部那一排环里，现在有一个写着 **`CNY 288.46`**：悬停显示余额 ¥288.46 / ¥300、已用 ¥11.54、用了 4%，环的填充也是 96%。

### 顺手记下的几条规律

- 这类「自定义额度环」本质是：**一个本地 HTTP 接口 + 几个 JSON 路径**，任何能查到余额的地方都能接。
- 中转站账号存在 Windows 凭据管理器里（`com.flyisland.app.relay-accounts`），不在配置文件里；改账号最稳的方式还是走设置界面。
- 用户的「余额」和「免费 token 额度」是两套账，接口分开，别混着讲。

## 🔌 发布版的一个小遗憾

我想过给灵动岛写个自定义插件面板（比如把博客文章数、待办提醒挂上去），翻源码发现插件的「本地开发」在发布版里被编译掉了——调 `load_development_plugin` 返回 `Developer mode is unavailable in this build`，改 `plugins-state.json` 也不会加载，只认插件市场内置索引里的包。所以自定义面板只能等官方开放。不过上面那种「自定义中转站额度环」已经算是官方留的口子了。

另外一件小事：我这台机器的组策略禁掉了所有应用的 Windows 通知 toast（`NoToastApplicationNotification = 1`）。一开始以为小岛会哑掉，实际上不影响——它是自绘的置顶窗口，会话状态、待办、剪贴板、护眼提醒都不走 toast；只有依赖系统 toast 的兜底提醒会静默失效。

## 🌙 结尾

三周用下来，fly-island 没有让我多干任何活。它只是让我**少切了几次窗口**：想看的消息在顶部，跑着的 AI 在顶部，歌在哪句在顶部，连学生代金券还剩多少钱也在顶部。

> 分心往往不是从「不想干活」开始的，而是从「切一下窗口看看」开始的。

仓库在这：`https://github.com/flyl1u/fly-island`（GPL-3.0）。不装也可以先去它官网的在线预览点两下——真实界面配演示数据，不用先下载。
