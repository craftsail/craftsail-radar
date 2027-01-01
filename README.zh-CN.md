<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="创作者中心图标">
</p>

<h1 align="center">创作者中心</h1>

<p align="center">
  写文章、做图片、看热点，都在你自己的电脑上。<br>
  给社交媒体创作者用。原名 Radar。
</p>

<p align="center">
  <a href="https://github.com/craftsail/craftsail-radar/releases/latest"><b>下载 macOS / Windows 版</b></a>
  ·
  <a href="#浏览器插件">浏览器插件</a>
  ·
  <a href="README.md">English</a> | 简体中文
</p>

---

创作者中心按你设定的监控项定期同步 YouTube、X、Reddit、TikTok、Instagram、RSS 和几十个热门榜单，把内容存在你自己的 Mac 上，按规则打分排序，帮你尽快看到正在起势的内容。你本机的 Claude（Claude Code 或 Claude Desktop）读取创作者中心的数据、提出选题、写好草稿；你负责审阅、修改、复制、发布。

## 功能

- **写内容**：从一个选题、一个链接或一个想法开始，写成 X 短帖或长文，长文带简介、配图和首条评论。
- **自动写稿**：按你定的时间给每个账号写好草稿，由你审阅和发布。
- **任务中心**：AI 正在做和做过的事都在这里，能看进度和记录，也能接着问。
- **做图片**：选一种画风或模板，给文章做封面和配图。由 OpenAI 的 Codex 来画，用你自己的 ChatGPT 账号。
- **今日**：你监控的所有内容里此刻正在涨的，按增速、爆款倍数和新鲜度排序。
- **榜单墙**：每个榜一张卡，带名次升降、新上榜、回榜、脱榜标记，以及同时上了多个平台的跨榜话题。
- **条目详情**：分数明细、互动曲线、正文和你的笔记。
- **选题建议**：Claude 把讲同一件事的帖子归成话题，用数字说明为什么是现在。你来采纳、稍后或拒绝，拒绝的原因会影响下一轮选题。
- **草稿**：Claude 为每个选题写两个版本。在创作者中心里改稿，有按平台计算的字数、人味分体检和历史版本，改好后复制去发布。
- **素材库**：存放你自己的片段、笔记和案例，让草稿建立在你的素材上，而不是改写别人的帖子。
- **助手**（`⌘J`）：在数据旁边用你自己的 API 密钥和模型聊天，或在内置终端里用 Claude Code。
- **多人设**：每个账号有自己的监控项、账号定位和写作风格。

## 数据源

**免费（无需账号）**：Hacker News、GitHub Trending、Hugging Face、Google 趋势、X 公开时间线、任意 RSS/Atom，以及中日韩榜单——微博热搜、抖音热榜、知乎热榜、B 站热门、V2EX、掘金、はてな、Qiita、Zenn、ニコニコ動画、GeekNews。

**免费，需自备密钥**：YouTube（关键词、频道、热门榜），用免费的 YouTube Data API 密钥。

**付费，经你自己的 [Apify](https://apify.com) 账号**：X 搜索、TikTok、Instagram、Reddit。Apify 免费套餐每月含 5 美元用量；添加监控项前创作者中心会显示预估费用，达到你设的月预算后自动停止。

## 安装

从[最新版本](https://github.com/craftsail/craftsail-radar/releases/latest)下载。

### macOS

**系统要求**：macOS 12 Monterey 或更高版本，Apple 芯片和 Intel 都支持。

1. 下载 `Radar-<版本号>-macos-universal.dmg`（文件名和 `radar.app` 沿用旧名，方便升级和保留数据）。
2. 打开后把 **创作者中心** 拖进 **应用程序**。
3. 从应用程序或启动台打开创作者中心。

创作者中心经过 Apple 签名和公证，打开时不会出现安全警告。

### Windows（预览版）

**系统要求**：Windows 10 或 11，64 位（x64），需要 Microsoft Edge WebView2 运行时（Windows 11 和较新的 Windows 10 已自带）。

1. 下载 `Radar-<版本号>-windows-amd64.exe`，放到你想放的文件夹，例如 `C:\Users\<用户名>\Apps\Radar\`。
2. 双击运行。exe 暂时没有代码签名，第一次运行时 Windows SmartScreen 可能拦截：点 **更多信息 → 仍要运行**。

Windows 版是预览版：内置的 Claude Code 终端和复制图片到剪贴板暂不可用。

### 升级

创作者中心会自动下载新版本，可以在 **设置 → 通用** 里关掉；也可以自己下载新版替换旧的应用（或 exe）。数据原样保留；创作者中心升级数据库前会先备份。

## 开始使用

1. 用 Google 或 GitHub 登录 craftsail，然后设置人设：这个账号做什么、给谁看、什么语气。
2. 在 **设置 → 监控源** 里添加监控项，或点 **添加推荐榜单**，从一组精选的免费榜单开始。
3. 可选：在 **设置 → 密钥** 里填 YouTube API 密钥和 Apify token。
4. 随时按 `H` 打开应用内的帮助中心。

<details>
<summary><b>获取 YouTube Data API 密钥（免费）</b></summary>

1. 打开 [Google Cloud Console](https://console.cloud.google.com/)，新建一个项目。
2. 进入 **API 和服务 → 库**，搜索 **YouTube Data API v3**，点击 **启用**。
3. 进入 **API 和服务 → 凭据 → 创建凭据 → API 密钥**，复制密钥。建议把密钥限制为只能调用 YouTube Data API v3。
4. 在创作者中心的 **设置 → 密钥** 里粘贴保存。

</details>

<details>
<summary><b>获取 Apify token（付费数据源）</b></summary>

1. 在 [apify.com](https://apify.com) 注册，免费套餐不用绑卡。
2. 打开 [Apify Console](https://console.apify.com/) → **Settings → API & Integrations**，复制 **Personal API token**。
3. 在创作者中心的 **设置 → 密钥** 里粘贴保存。
4. 在 **设置 → 付费** 里开启付费数据源，设置月预算，勾选要用的数据源。

</details>

## 浏览器插件

刷 X 时看出哪条帖子正在火，一键存成素材，管理想常互动的好友。支持 Chrome、Edge、Brave、Arc、Vivaldi，不装创作者中心也能用；装了创作者中心，看过和收藏的帖子会直接存到这台电脑，不经过服务器。

### 安装插件

创作者中心 0.3.1 起自带插件：

1. 在创作者中心打开 **设置 → 浏览器插件**，点 **安装**，会打开浏览器的扩展页和插件文件夹。
2. 在扩展页打开「开发者模式」。
3. 把 `craftsail-extension` 文件夹拖进扩展页。

创作者中心显示「已连接」就好了，再刷新一下已经打开的 X 页面。看过的帖子点右上角的「插件」就能看到，收藏的在「素材库」。

后两步要自己做，因为浏览器不允许软件代装插件。文件夹别删，「开发者模式」别关，否则插件会停用。

### 更新和卸载

- **更新**：不用管。创作者中心会带来新版，关掉所有 X 页面后插件自己换上。0.4.0 要按上面重新装一次。
- **卸载**：在 `chrome://extensions` 移除 craftsail，再删掉个人文件夹里的 `craftsail-extension`。

<details>
<summary><b>不装创作者中心，只装插件</b></summary>

**Mac**：打开「终端」，粘贴这一行，按回车：

```bash
curl -fsSL https://github.com/craftsail/craftsail-radar/releases/download/extension/install.sh | bash
```

**Windows**：从[插件下载页](https://github.com/craftsail/craftsail-radar/releases/tag/extension)下载 `craftsail-extension.zip`，整个解压，双击 `install-windows.bat`。

然后在 `chrome://extensions` 打开「开发者模式」，点「加载已解压的扩展程序」，选个人文件夹里的 `craftsail-extension`。更新时再做一遍，并点插件卡片上的刷新箭头。

</details>

## 和 Claude 配合写稿

创作者中心自带 MCP 服务器，Claude 可以读取你的数据、保存选题建议、把草稿写回创作者中心。**设置 → 连接 Claude** 里有带正确路径的现成命令，可一键复制。

**Claude Code**：运行一次（Windows 上把路径换成你的 `radar.exe` 所在位置）：

```bash
claude mcp add --scope user radar -- /Applications/radar.app/Contents/MacOS/radar mcp
```

**Claude Desktop**：在 `~/Library/Application Support/Claude/claude_desktop_config.json` 里加入下面的内容，然后完全退出再打开 Claude Desktop：

```json
{
  "mcpServers": {
    "radar": {
      "command": "/Applications/radar.app/Contents/MacOS/radar",
      "args": ["mcp"]
    }
  }
}
```

在 Claude Code 里的日常用法：

```
/mcp__radar__pick_topics 1 reddit x 5    # 为人设 1 从 Reddit 挑 5 个适合发 X 的选题
/mcp__radar__write_drafts 1              # 为你采纳的选题写草稿
```

Claude 可以读写选题建议和草稿，但**不能**删除数据、替你采纳选题、把草稿标记为已发布、修改你的设置、花钱或读取你的密钥。

## 隐私与数据

- 你抓取的内容、素材和草稿都存在你的电脑上。创作者中心连接你添加的数据源；用助手聊天时还会连接你配置的模型服务。
- 使用创作者中心需要登录 craftsail。检查新版本和登录时，它会告诉 craftsail.com 一个随机安装编号、版本和系统，登录后还有你的账号，用来统计有多少台在用。你主动分享到 craftsail 的内容会公开。
- 插件只读 X 页面上已经显示的内容，不读密码、Cookie 和私信，也不替你点赞、回复或关注。详见[隐私说明](https://craftsail.com/privacy/)。
- API 密钥和 Apify token 存在 macOS 钥匙串（Windows 上是凭据管理器）里，不写入数据库。
- 数据保存在 `~/Library/Application Support/radar/`（Windows 上是 `%AppData%\radar\`）。创作者中心每天自动备份（保留 14 份），每次升级前也会备份；还可以在 **设置 → 通用** 里加一个第二备份位置，例如 iCloud 云盘里的文件夹。
- 网络代理依次使用：创作者中心设置里的代理、`HTTPS_PROXY` 环境变量、macOS 系统代理。

## 卸载

把 `radar.app` 从应用程序里删掉即可（Windows 上删掉 `radar.exe`）。数据和备份仍保留在上面说的数据文件夹里，不需要的话把它也删掉。密钥可以在"钥匙串访问"（Windows 上是凭据管理器）里删除。

## 反馈

遇到问题或有建议，欢迎[提交 issue](https://github.com/craftsail/craftsail-radar/issues)。报告问题时请写上你下载的创作者中心版本和 macOS 版本。

本仓库只用于发布安装包和文档，创作者中心的源码不公开。第三方许可证见 `radar.app/Contents/Resources/THIRD_PARTY_NOTICES.md`。
