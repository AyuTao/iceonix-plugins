# 冰爪 Iceonix 插件

对 Claude Code、Codex 说一句，把视频和图文发到抖音、小红书、视频号、B站、YouTube 等平台。AI 写标题和文案，你 Mac 上的[冰爪](https://iceonix.com)用你自己的账号去发。

> 用冰爪把桌面上的海边 vlog.mov 发到抖音和小红书，标题和文案你来写，先给我看一眼。

- **用你自己的账号**：平台登录留在你的 Safari 里，密码和 Cookie 不经过 AI，也不经过插件。
- **你点头才发**：真实发布必须带上你的确认，没有确认，冰爪会拒绝。
- **不重复发**：看不清有没有发成，就停下来等你看，不会自己再发一遍。

冰爪 App 免费版能用 1 个平台，AI 也能发；新注册先送 14 天全部平台，之后 ¥99 买断。

> 本仓库由冰爪主仓库自动同步，请不要直接在这里提交修改。

## 安装

先装好冰爪 App，再装插件。

1. 准备一台 M 系列芯片的 Mac，macOS 15 或更高，从 [iceonix.com](https://iceonix.com) 下载冰爪。
2. 打开一次，照着引导登录、给「辅助功能」和「自动化」权限，再连上要发的平台。
3. 装插件：

**Claude Code**

```bash
claude plugin marketplace add AyuTao/iceonix-plugins
claude plugin install iceonix@iceonix
```

**Codex**

```bash
codex plugin marketplace add AyuTao/iceonix-plugins
codex plugin add iceonix@iceonix
```

也可以在 Codex 里输入 `/plugins`，找到「冰爪 Iceonix」安装。

**Claude 桌面版、WorkBuddy、Antigravity、Hermes** 不用装插件：在冰爪里按 `⌘,` 打开设置，到「连接 AI」点「连接」，再重启那个工具。Claude Code 和 Codex 也能这样连，和装插件选一种就行。

装好后新开一个对话，说「用冰爪看看我各平台的登录状态」。能答上来，就是连通了。

## 可以这样说

发布：

- 用冰爪把桌面上的海边 vlog.mov 发到抖音、小红书和视频号，标题和文案按各平台的习惯分别写
- 把这 6 张图发到小红书，定在明天早上 9 点
- 这条先在视频号预演一遍，填好就停，别真发
- 看看刚才那批发得怎么样，没成功的平台再试一次

登录和评论：

- 看看我哪些平台掉登录了，把二维码给我扫
- 我小红书最新那条笔记下面，大家都在说什么？

公众号：

- 把这篇文章排好版，存到公众号草稿箱

预演会打开平台、上传素材、填好内容，只差最后一下不点。

## 能发到哪

| 内容 | 平台 |
| --- | --- |
| 视频 | 视频号、抖音、小红书、B站、快手、今日头条、YouTube、TikTok、Instagram、Facebook、X、Threads |
| 图文 | 上面除了 YouTube 都行，再加微信朋友圈 |
| 公众号 | 只存草稿，群发由你自己点 |

各平台的字数、定时和声明差别，见[各平台说明](https://iceonix.com/docs/zh/17-platform-details)。

## 在面板里确认

有些事看一眼、点一下更快：核对正文、扫码登录、看每个平台发得怎么样。这时 AI 会打开冰爪面板：

| 工具 | 面板在哪 |
| --- | --- |
| Claude 桌面版 | 直接显示在对话里 |
| Codex | 右侧的内置浏览器 |
| Claude Code 等终端工具 | AI 给一个本机链接，点开在浏览器里操作 |

在面板里保存，改的只是草稿；要真发，还得在对话里确认。

## 先说清楚

- 自动发布有被平台限制的风险，冰爪不保证不封号，也不刷量、不养号。发什么、发多少，你来定。
- 冰爪发布时会操作 Safari，那几分钟先别碰键盘鼠标。
- 插件里只有 MCP 配置和使用说明，没有可执行文件。它只连你本机的冰爪 App，面板链接也只在本机能打开。

## 更新

```bash
claude plugin marketplace update iceonix   # Claude Code
codex plugin marketplace upgrade           # Codex
```

插件版本跟着冰爪 App 走，更新 App 后也更新一下插件。

## English

Tell Claude Code or Codex what to post, and Iceonix publishes your videos and image posts to YouTube, X, Instagram, TikTok, Douyin, Xiaohongshu, WeChat Channels and more. Your AI writes the copy; the Iceonix app on your Mac does the publishing in your own Safari, with your own accounts.

- Real publishing always needs your confirmation.
- If the result is unclear, it stops and waits for you instead of posting twice.
- The free plan covers one platform. New accounts get 14 days of all platforms, then US$19.99 once.

You need an Apple Silicon Mac with macOS 15 or later. Install the app from [iceonix.com](https://iceonix.com/en/), open it once, then:

```bash
claude plugin marketplace add AyuTao/iceonix-plugins && claude plugin install iceonix@iceonix
codex plugin marketplace add AyuTao/iceonix-plugins && codex plugin add iceonix@iceonix
```

Automated posting can get an account restricted. Iceonix can't guarantee it won't happen, and it doesn't do fake engagement.

## License

GPL-3.0-only
