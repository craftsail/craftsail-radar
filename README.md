<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Creator Center icon">
</p>

<h1 align="center">Creator Center</h1>

<p align="center">
  Write posts, make pictures and spot trends, on your own computer.<br>
  For social media creators. Formerly called Radar.
</p>

<p align="center">
  <a href="https://github.com/craftsail/craftsail-radar/releases/latest"><b>Download for macOS and Windows</b></a>
  ·
  <a href="#browser-extension">Browser extension</a>
  ·
  English | <a href="README.zh-CN.md">简体中文</a>
</p>

---

Creator Center watches the sources you choose — YouTube, X, Reddit, TikTok, Instagram, RSS and dozens of trending charts — on a schedule, stores everything on your Mac, and ranks it so you see rising content early. Then the Claude you already use (Claude Code or Claude Desktop) reads Creator Center's data, proposes topics and writes drafts. You review, edit, copy and publish.

The interface is in English and Simplified Chinese. The files you download and the app itself (`radar.app`) keep their old name, so updates and your data carry over.

## Features

- **Writing** — start from a topic, a link or an idea and get a short post or a long article for X, with intro, pictures and a first comment.
- **Automatic writing** — writes drafts for each account on a schedule. You review and publish them yourself.
- **Tasks** — progress and records of everything the AI is doing or has done, and you can ask a follow-up on any of it.
- **Pictures** — pick a style or a template, and make a cover or an illustration for your post. Drawn by OpenAI Codex with your own ChatGPT account.
- **Today** — what is rising right now across everything you watch, ranked by velocity, breakout multiple and freshness.
- **Chart wall** — one card per trending chart, with rank changes (up / down / new / back / dropped), and topics that are trending on several platforms at once.
- **Item detail** — score breakdown, engagement curve, full text, your notes.
- **Topic proposals** — Claude groups related posts into topics and explains why now, with numbers. You accept, snooze or reject them; your reasons shape the next round.
- **Drafts** — Claude writes two versions per topic. Edit them in Creator Center with per-platform length counts, a "sounds human" check and version history, then copy and publish.
- **Materials** — keep your own clips, notes and examples so drafts are built on your material, not rewrites.
- **Assistant** (`⌘J`) — chat with a model using your own API key, or run Claude Code in a built-in terminal, next to your data.
- **Personas** — separate watches, positioning and writing style for each account you run.

## Sources

**Free (no account needed):** Hacker News, GitHub Trending, Hugging Face, Google Trends, X public timelines, any RSS/Atom feed, and Asian charts — Weibo, Douyin, Zhihu, Bilibili, V2EX, Juejin, Hatena, Qiita, Zenn, Niconico and GeekNews.

**Free with your own key:** YouTube (search, channels, trending) with a free YouTube Data API key.

**Paid, via your own [Apify](https://apify.com) account:** X search, TikTok, Instagram and Reddit. Apify's free plan includes US$5 of usage per month; Creator Center shows an estimate before you add a watch and stops at the monthly budget you set.

## Install

Download from the [latest release](https://github.com/craftsail/craftsail-radar/releases/latest).

### macOS

**Requirements:** macOS 12 Monterey or later, on Apple silicon or Intel.

1. Download `Radar-<version>-macos-universal.dmg`.
2. Open it and drag **Creator Center** into **Applications**.
3. Open Creator Center from Applications or Launchpad.

Creator Center is signed and notarized by Apple, so it opens without security warnings.

### Windows (preview)

**Requirements:** Windows 10 or 11, 64-bit (x64), with the Microsoft Edge WebView2 Runtime (built into Windows 11 and current Windows 10).

1. Download `Radar-<version>-windows-amd64.exe` and put it in a folder of your choice, e.g. `C:\Users\<you>\Apps\Radar\`.
2. Double-click it. The exe is not code-signed yet, so Windows SmartScreen may warn on first run: click **More info → Run anyway**.

The Windows version is a preview: the built-in Claude Code terminal and copying images to the clipboard are not available yet.

### Updating

Creator Center downloads new versions by itself; you can turn that off in **Settings → General**. Or download the new version and replace the old app (or exe). Your data stays where it is; Creator Center backs up the database before upgrading it.

## Getting started

1. Sign in to craftsail with Google or GitHub, then set up a persona: what the account is about, who it is for, its tone.
2. Add watches in **Settings → Sources**, or click **Add recommended charts** to start with a curated set of free charts.
3. Optional: add a YouTube API key and an Apify token in **Settings → Keys**.
4. Press `H` any time for the in-app help center.

<details>
<summary><b>Getting a YouTube Data API key (free)</b></summary>

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and create a project.
2. Go to **APIs & Services → Library**, find **YouTube Data API v3** and click **Enable**.
3. Go to **APIs & Services → Credentials → Create credentials → API key** and copy it. Restricting the key to the YouTube Data API v3 is recommended.
4. Paste it into Creator Center under **Settings → Keys**.

</details>

<details>
<summary><b>Getting an Apify token (paid sources)</b></summary>

1. Sign up at [apify.com](https://apify.com). The free plan needs no credit card.
2. In the [Apify Console](https://console.apify.com/), open **Settings → API & Integrations** and copy your **Personal API token**.
3. Paste it into Creator Center under **Settings → Keys**.
4. In **Settings → Paid**, turn on paid sources, set a monthly budget and pick the sources you want.

</details>

## Browser extension

See which X posts are taking off, save them as material, and keep up with the people you want to talk to. It runs in Chrome, Edge, Brave, Arc and Vivaldi, with or without Creator Center. With Creator Center, the posts you see and save are kept on your computer, not on a server.

### Install the extension

It comes with Creator Center 0.3.1 and later:

1. In Creator Center, open **Settings → Browser extension** and click **Install**. Your browser's extensions page and the extension's folder open.
2. On that page, turn on **Developer mode**.
3. Drag the `craftsail-extension` folder onto the page.

Creator Center shows **Connected** when it works. Then reload the X pages you have open. To see the posts it brought, click **Extension** at the top right; saved ones are in **Materials**.

The last two steps are yours because browsers don't let an app add an extension. Keep the folder and leave Developer mode on, or the extension stops.

### Update or remove it

- **Update:** nothing to do. Creator Center brings new versions, and the extension switches over once your X pages are closed. Version 0.4.0 needs one more install as above.
- **Remove:** remove craftsail in `chrome://extensions`, then delete the `craftsail-extension` folder in your home folder.

<details>
<summary><b>Install it without Creator Center</b></summary>

**Mac:** paste this line into Terminal and press Enter:

```bash
curl -fsSL https://github.com/craftsail/craftsail-radar/releases/download/extension/install.sh | bash
```

**Windows:** download `craftsail-extension.zip` from the [extension's download page](https://github.com/craftsail/craftsail-radar/releases/tag/extension), unzip all of it, and double-click `install-windows.bat`.

Then turn on **Developer mode** in `chrome://extensions`, click **Load unpacked** and pick `craftsail-extension` in your home folder. To update, do the same again and click the reload arrow on the extension's card.

</details>

## Write with Claude

Creator Center includes an MCP server, so Claude can read your data, save topic proposals and write drafts back into Creator Center. **Settings → Connect Claude** shows ready-to-copy commands with the right paths.

**Claude Code** — run once (on Windows, use the path of your `radar.exe` instead):

```bash
claude mcp add --scope user radar -- /Applications/radar.app/Contents/MacOS/radar mcp
```

**Claude Desktop** — add this to `~/Library/Application Support/Claude/claude_desktop_config.json`, then quit and reopen Claude Desktop:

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

A typical day in Claude Code:

```
/mcp__radar__pick_topics 1 reddit x 5    # propose 5 topics from Reddit for X, for persona 1
/mcp__radar__write_drafts 1              # write drafts for the topics you accepted
```

Claude can read and write proposals and drafts. It cannot delete data, accept topics for you, mark posts as published, change your settings, spend money or read your keys.

## Privacy and data

- What you fetch, your materials and your drafts are stored on your computer. Creator Center talks to the sources you add and, if you use the assistant chat, the model provider you configure.
- Creator Center needs you to sign in to craftsail. When it checks for updates and when you sign in, it tells craftsail.com a random install ID, its version and your system, plus your account once signed in, to count the installs in use. Anything you choose to share on craftsail is public.
- The extension reads only what X already shows on the page. It doesn't read passwords, cookies or messages, and never likes, replies or follows for you. See [Privacy](https://craftsail.com/en/privacy/).
- API keys and the Apify token are stored in the macOS Keychain (Windows Credential Manager on Windows), never in the database.
- Data lives in `~/Library/Application Support/radar/` on macOS and `%AppData%\radar\` on Windows. Creator Center backs it up daily (14 copies kept) and before every upgrade, and you can add a second backup location such as an iCloud Drive folder in **Settings → General**.
- Creator Center uses your proxy setting, `HTTPS_PROXY`, or the macOS system proxy, in that order.

## Uninstall

Delete `radar.app` from Applications (on Windows, delete `radar.exe`). Your data and backups stay in the data folder above — delete it too if you want them gone. Keys can be removed in Keychain Access (Credential Manager on Windows).

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/craftsail/craftsail-radar/issues). For bugs, include the Creator Center version you downloaded and your macOS version.

This repository holds releases and documentation only; Creator Center's source code is not public. Third-party licences are listed in `radar.app/Contents/Resources/THIRD_PARTY_NOTICES.md`.
