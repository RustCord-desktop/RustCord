<div align="center">

<img src="apps/rustcord/assets/rustcord.svg" width="128" alt="RustCord logo">

# RustCord

**A lightweight, native Discord client for Windows, Linux and macOS, written in Rust.**<br>
No Electron, no browser engine: one small program that looks and feels like Discord.

<a href="#install">📦 Install</a> •
<a href="#highlights">⚡ Highlights</a> •
<a href="#showcase">✨ Showcase</a> •
<a href="#benchmarks">📊 Benchmarks</a> •
<a href="#features">📋 Features</a> •
<a href="#rencord">🧩 Rencord</a> •
<a href="#faq">❓ FAQ</a>

<img src="docs/screenshots/chat.png" width="900" alt="RustCord showing a server's chat, channel list and member list">

</div>

> [!WARNING]
> RustCord is unofficial and not made or endorsed by Discord. Third-party clients are against
> Discord's Terms of Service and could get your account flagged. Use it at your own risk.

<a id="install"></a>
## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [RustCordSetup_x64.7z](../../releases) | Run installer → launch RustCord |
| **Linux x64** | [RustCord-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Universal (Apple Silicon and Intel)** | [RustCord-macos-universal.dmg](../../releases) | Open DMG → drag to Applications |

**Windows:** Windows 10 (1903 or newer) or Windows 11; no administrator rights needed.

- The installer isn't code-signed, so SmartScreen may warn the first time: **More info → Run anyway**.
- Check your download against its `.sha256` file with
  `(Get-FileHash -Algorithm SHA256 .\RustCordSetup-<version>.exe).Hash`.
- Updating is running a newer installer: your settings and login stay.

**Linux (experimental):**

- Needs a 64-bit distribution from 2022 or newer (Ubuntu 22.04+, Debian 12+, Fedora 36+, Arch…)
  with WebKitGTK 4.1 for the login page.
- Chat, voice calls and everything else work; Go Live screen sharing and the camera are
  Windows-only for now. On a Wayland desktop RustCord runs through XWayland.
- New on Linux, so please report problems.

**macOS (experimental):** one app for Apple Silicon and Intel Macs, macOS 11 or newer.

- It isn't notarized by Apple, so macOS blocks the first start: try to open it once, then choose
  **System Settings → Privacy & Security → Open Anyway**. (Or in Terminal:
  `xattr -dr com.apple.quarantine /Applications/RustCord.app`.)
- After an update macOS may ask whether RustCord can use its saved login in your Keychain:
  **Always Allow**. It asks for the microphone in your first call.
- Chat, voice calls, Rich Presence and the unread badge on the Dock icon work; Go Live screen
  sharing, the camera, video attachments, desktop notifications and spell checking are
  Windows-only for now.
- New on macOS, so please report problems.
  Check your download with `shasum -a 256 -c RustCord-<version>-macos-universal.dmg.sha256`.

<a id="highlights"></a>
## ⚡ Highlights

- 🪶 **Light:** one native process, idling around 50 MB of RAM in the background and well under 1% CPU.
- 🚀 **Fast:** your servers are on screen about a third of a second after you start it.
- 🎨 **Looks like Discord:** Discord's layout, icons, font, colours, Nitro gradient themes and menus, rebuilt natively.
- 🎙️ **Voice, video and Go Live:** calls with noise suppression, camera, screen sharing up to 60 fps, soundboard.
- 🧩 **Rencord:** a built-in mod system with ports of popular Vencord plugins, plus Vencord/BetterDiscord themes.
- 🔒 **Private:** no telemetry, no tracking calls, your token stays in your system's credential store.
- 🖥️ **Windows, Linux and macOS:** a Windows installer, and experimental Linux and macOS builds.

<a id="showcase"></a>
## ✨ Showcase

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/themes.png" alt="The same chat in four Nitro colour themes"><br><sub><b>Every Nitro colour theme</b>: Chroma Glow, Neon Nights, Hexagon, Sunset and more</sub></td>
    <td width="50%"><img src="docs/screenshots/process-viewer.png" alt="The Process Viewer"><br><sub><b>Process Viewer:</b> see exactly what RustCord uses</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/emoji-picker.png" alt="The emoji picker"><br><sub><b>Emoji, GIF and sticker pickers</b> with search and favourites</sub></td>
    <td>
      <img src="docs/screenshots/profile.png" width="48%" alt="A profile card">
      <img src="docs/screenshots/message-menu.png" width="40%" alt="The message menu"><br>
      <sub><b>Profile cards and message menus</b> laid out like Discord's</sub>
    </td>
  </tr>
</table>

<sub>Screenshots are from demo mode (`--demo`), which runs with simulated servers and no account.</sub>

<a id="benchmarks"></a>
## 📊 Benchmarks

Measured with RustCord 0.4.36 (release build) on Windows 11, logged in to a real account:

| | RustCord |
| --- | --- |
| Processes | **1** (plus WebView2 only while you log in) |
| RAM, idle in the background | **~50 MB** working set, ~250 MB private |
| CPU, idle | **0.2–1 %** of one core |
| Account on screen after start | **~0.35 s** |
| Installer download | **~18 MB** |

The official app and Electron-based clients run a full Chromium browser with several processes.
Compare them yourself in Task Manager, or open RustCord's **Settings → Performance → Process Viewer**, which
shows what RustCord uses, live.

<a id="features"></a>
## 📋 Features

<details open>
<summary><b>💬 Chat</b></summary>

- Live messages with resume and reconnect; history loads as you scroll up and keeps your place
- Sending, replies (with a ping toggle), editing (↑ edits your last message), deleting, typing indicators
- Discord markdown: bold, italics, underline, strike, spoilers, quotes, lists, headings, subtext,
  masked links, mentions, custom emoji, `<t:…>` timestamps, and code blocks highlighted in
  Discord's colours (Rust, JS/TS, Python, the C family, Lua, shell, SQL, JSON/YAML/TOML, CSS, diff, HTML)
- Images, files, embeds, stickers, forwarded messages, polls, and an audio player for attachments
- Emoji (Twemoji, jumbo emoji), reactions, and emoji, GIF and sticker pickers
- Uploads by button, drag and drop or paste (screenshots, copied pictures and files)
- Discord's message menu and hover toolbar, the red NEW line and the "new messages since…" bar
- Forum channels, threads and the Threads list

</details>

<details>
<summary><b>🏠 Servers, DMs and friends</b></summary>

- Servers with folders, categories and per-channel permission checks, so hidden channels stay hidden
- DMs and group DMs, unread state and mention badges synced with Discord
- Friends page (online, all, pending, blocked), quick switcher, invites, muting and notification levels
- Remembers where you were in every server and chat, also after a restart
- Desktop notifications and a tray icon

</details>

<details>
<summary><b>🎙️ Voice and video</b></summary>

- Voice channels and calls: mute, deafen, devices, volumes, Voice Isolation (noise suppression),
  ping stats and automatic rejoin
- Per-person volume (0–200 %) and local mute, plus server mute, deafen and disconnect with permissions
- Camera video in calls
- Go Live: share a screen or window at 720p, 1080p or source quality, 15–60 fps, with audio on
  Windows 11; watch other people's streams
- Soundboard: every server's sounds and Discord's, and you hear the ones others play
- End-to-end encrypted calls (Discord's DAVE protocol)

</details>

<details>
<summary><b>👤 Profiles and presence</b></summary>

- Profile cards and full profiles: banners, badges, pronouns, bios, roles, mutual friends and servers, connections
- Names in role colours, role icons, server tags, avatar decorations, nameplates
- Statuses, custom statuses and activities; set your own from the account menu
- Rich Presence: games that support Discord's RPC show up as your activity
- Spotify: see what friends are playing, a Spotify controller and Listen Along

</details>

<details>
<summary><b>🎨 Look and feel</b></summary>

- Discord's Dark, Ash and Onyx themes, your account's Nitro client theme and every Nitro gradient preset
- Discord's font (gg sans), icons and layout sizes, including a resizable sidebar
- Vencord and BetterDiscord themes through [Rencord](#rencord)

</details>

Not yet: Activities, and bookmarks, reminders and apps (no public API for them).

<a id="rencord"></a>
## 🧩 Rencord

Rencord is RustCord's own client-mod system, inspired by Vencord. Vencord plugins patch Discord's
web code, which RustCord doesn't have, so they can't run as they are. Rencord gives plugins
native hooks at the same points instead, and popular plugins are ported to them by hand.

| Plugin | Vencord equivalent | What it does |
| --- | --- | --- |
| MessageLogger | MessageLogger | Keeps deleted messages (red text or overlay) and shows edit history. Ignore lists for users, channels and servers. |
| ClearURLs | ClearURLs | Strips tracking parameters (`utm_*`, `fbclid`, `si`, Amazon `/ref=`, …) from links before they're sent. Custom rules supported. |
| MessageSelect | (none) | Hold Ctrl + Shift to select several messages at once. |

Plugins are switched on and configured in **⚙ → Rencord Plugins**. A plugin that crashes is
turned off instead of taking RustCord down.

**Themes:** ⚙ → **Themes** takes a Vencord/BetterDiscord theme URL or a local `.css` file, plus
QuickCSS. Rencord resolves the theme's CSS variables and maps its colours onto RustCord (layout
rules, fonts and background images don't carry over).

<a id="privacy"></a>
## 🔒 Privacy and security

- **Logging in** happens on Discord's own login page (password, 2FA, captcha, QR code, passkey),
  shown in an embedded browser (WebView2 on Windows, WebKitGTK on Linux, WebKit on macOS) and
  closed as soon as you're in. RustCord only receives the session token, keeps it in Windows
  Credential Manager, your Linux desktop's keyring or the macOS Keychain, and only ever sends it
  to discord.com.
- **No telemetry:** RustCord sends none and doesn't call Discord's tracking endpoints.
- **Blending in:** it presents itself to Discord as Discord's own web client, and paces its
  requests like it, because clients that stand out risk being flagged by Discord's anti-spam.
- **Local data:** so your account opens instantly, a snapshot of it (servers, channels, DMs,
  friends, read states; never the token) is kept in `%LOCALAPPDATA%\RustCord`, encrypted for
  your Windows account, and deleted when you log out. On Linux it's in `~/.cache/rustcord`, on
  macOS in `~/Library/Caches/dev.RustCord.RustCord`, and not encrypted there yet.

<details>
<summary><b>Everything RustCord connects to</b></summary>

- discord.com and Discord's CDN
- jsDelivr, for the Twemoji images (it sees your IP address and which emoji are drawn)
- the hosts of images, link previews and media players in messages (YouTube, Spotify, Twitch,
  Tenor and so on), as Discord's own client does, and hCaptcha when Discord asks for a captcha
- any theme URL you enter
- Spotify's Web API, for the Spotify controller and Listen Along, with the Spotify token
  Discord keeps for your connected account
- the RustCord registry, **only if you turn on** Settings → Data & Privacy → **Show that I use
  RustCord** (off by default). RustCord then says hello every few minutes with a SHA-256 of
  your user ID, which is what the RustCord badge is made from, and asks about the profiles you
  open in the same form. The registry stores no IDs, but anyone who already knows an ID can ask
  whether that person uses RustCord and when they were last seen.

</details>

<details>
<summary><b>💾 What the installer does</b></summary>

It installs for your Windows account only, without administrator rights, into
`%LOCALAPPDATA%\Programs\RustCord`, with a Start menu shortcut, an optional desktop shortcut and
an entry in **Settings → Apps → Installed apps**. A newer installer updates RustCord in place
and keeps your settings and login; it warns before replacing a newer version with an older one.

Uninstalling removes the program, its shortcuts and its Installed apps entry. Your settings and
login stay unless you tick **Also delete my settings, cache and saved login**.

For scripts: `RustCordSetup.exe /S [--dir <folder>] [--no-desktop] [--no-launch]` installs
silently, and `rustcord-uninstall.exe /S [--delete-data]` removes it.

</details>

<a id="faq"></a>
## ❓ FAQ

<details>
<summary><b>Can I get banned for using RustCord?</b></summary>

Any third-party client is against Discord's Terms of Service, so it's possible. RustCord does
what it can to look like Discord's own web client: the same identity, the same request pacing
and no automation. It can't make guarantees, though.

</details>

<details>
<summary><b>Is my token safe?</b></summary>

You log in on Discord's own page. RustCord stores the token in Windows Credential Manager (on
Linux, your desktop's keyring; on macOS, the Keychain), sends
it only to discord.com, never writes it to its logs or cache, and has no server of its own that
ever sees it.

</details>

<details>
<summary><b>Does it run on macOS or Linux?</b></summary>

Both, as experimental builds (see [Install](#install)), macOS on Apple Silicon and Intel.
Everything but Go Live screen sharing and the camera; on macOS also no video attachments,
desktop notifications or spell checking yet.

</details>

<details>
<summary><b>Can I use my Vencord plugins?</b></summary>

Not directly. Vencord plugins patch Discord's web code, which RustCord doesn't have. Popular
ones are ported to [Rencord](#rencord) by hand, and Vencord/BetterDiscord themes work for colours.

</details>

<details>
<summary><b>Why does it look exactly like Discord?</b></summary>

That's the point: the same Discord you know, without the browser underneath. Sizes, colours,
icons and behaviour are taken from Discord's web client and rebuilt natively.

</details>

## 📜 License

RustCord is released under the PolyForm Noncommercial License 1.0.0:

- ✅ Use it, change it and share it for free, for anything noncommercial.
- ✅ Credit is required: every copy and every project built on RustCord's code must keep this line:
  `Required Notice: Copyright (c) 2026 VRonGitHub (https://github.com/VRonGitHub/RustCord)`
- ❌ No commercial use: you may not sell RustCord or a version of it, or use it to make money.

The voice crate (`crates/voice`) is adapted from an MIT-licensed project and stays under
MIT OR Apache-2.0 (see its NOTICE). Third-party code and assets keep
their own licences: see THIRD_PARTY_NOTICES.md. Discord's name, logo,
artwork and fonts belong to Discord Inc. and its licensors and aren't covered by RustCord's licence.

<div align="center">
<sub>Made with 🦀 and Rust. Not affiliated with Discord Inc.</sub>
</div>
