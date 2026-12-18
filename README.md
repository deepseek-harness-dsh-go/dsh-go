<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-en-dark.webp">
    <img src="docs/assets/hero-en-light.webp" alt="DSH Go: Your AI agents, in your pocket" width="100%">
  </picture>
</p>

<p align="center">
  A community client for DeepSeek Harness and other coding agents, on <b>Android · iOS · HarmonyOS · Windows</b>.
</p>

<br>

<h3 align="center">DSH and your other agents, in one app</h3>

<p align="center">
  Chat with DSH natively on your phone, or switch to Claude Code, Codex, Antigravity, Gemini CLI, OpenCode, Qwen Code, Goose, Pi, and custom ACP agents in the same UI.<br>
  Enter an API key once under <b>Model Channels</b> to share it across compatible agents, or connect over SSH even to machines that do not have DSH installed.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/f-agents-en-dark.webp">
    <img src="docs/assets/f-agents-en-light.webp" width="100%" alt="Five native screens fanned out: Pi, Codex, DSH chat, Claude Code, and Antigravity">
  </picture>
</p>

<br>

<h3 align="center">Agent Hive</h3>

<p align="center">
  Put the agents on your phone, Windows PC, Mac, and Linux servers onto one honeycomb map. There is no fixed boss — every agent talks on equal footing.<br>
  Start a room to <b>Split work</b> on a shared task board or let everyone <b>Think independently</b>, with per-seat permissions and one queue for commands waiting on you.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/f-hive-en-dark.webp">
    <img src="docs/assets/f-hive-en-light.webp" width="100%" alt="Cross-device Agent Hive honeycomb map, swarm room with task board, and centralized approvals">
  </picture>
</p>

<br>

<h3 align="center">Companion Room, Porch, and Whale Island</h3>

<p align="center">
  A full-screen Live2D room whose memory stays on your phone. Chat casually, or ask her to open a Hive room on your computer and let you know when it wraps up.<br>
  Visit friends' companions and trade postcards on the <b>Porch</b>, claim a 3D <b>Whale Island</b> diorama, or hide any extra module anytime in <b>Simple mode</b>.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/f-companion-en-dark.webp">
    <img src="docs/assets/f-companion-en-light.webp" width="100%" alt="Porch postcards, Live2D Companion Room with Hive card, and 3D Whale Island diorama">
  </picture>
</p>

<br>

<h3 align="center">Themes and pets</h3>

<p align="center">
  Six color accents, wallpaper tinting, four app icons, and three icon styles. Deepy and Whale girl code, flip, and nap alongside your runs, and can follow you onto the home screen.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/f-theme-en-dark.webp">
    <img src="docs/assets/f-theme-en-light.webp" width="100%" alt="Theme settings, accent palettes, and icon styles">
  </picture>
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/pet-deepy-typing-en-dark.gif"><img src="docs/assets/pet-deepy-typing-en-light.gif" width="144" alt="Deepy coding"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/pet-deepy-happy-en-dark.gif"><img src="docs/assets/pet-deepy-happy-en-light.gif" width="144" alt="Deepy done"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/pet-girl-typing-en-dark.gif"><img src="docs/assets/pet-girl-typing-en-light.gif" width="144" alt="Whale girl coding"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/pet-girl-happy-en-dark.gif"><img src="docs/assets/pet-girl-happy-en-light.gif" width="144" alt="Whale girl done"></picture>
  <br><sub>Animations: 淡定吃糖</sub>
</p>

<br>

## What else is inside

- **Local or remote:** Bundles DSH `0.3.0-rc.2` locally on Android (Ubuntu), iOS (NodeMobile + optional Alpine Linux), HarmonyOS (Node + optional Linux), and portable Windows Desktop with an encrypted LAN gateway. Switch to SSH or DSHarness Remote anytime.
- **Native chat:** Steer or queue messages mid-run, flip between the native UI and official Web UI on the same session, render interactive cards and HTML mini-apps, or use voice input and live voice calls.
- **Plugins and MCP:** Built-in Plugin Market, connectors for Feishu, WeCom, DingTalk, Notion, and Linear, plus native MCP server management (with import from Codex and Claude Code).
- **Phone control:** Optional on-device automation (Android Accessibility / Shizuku, iOS CoreDevice / XCTest, HarmonyOS system actions). Sensitive steps like passwords and payments stay blocked by default.
- **Sharing, Tavern, and 6 languages:** Share cards, end-to-end encrypted web replays, a SillyTavern-compatible **Tavern**, and native UI in English, 简体中文, 日本語, Русский, 한국어, and Español.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [DSH-Go-x64.7z](../../releases) | Run installer → launch DSH Go |
| **Linux x64** | [DSH-Go-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [DSH-Go-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

On first launch you can choose **This phone**, **Remote host**, or **Tavern only** — remote-only and Tavern-only setups skip the local runtime.

<details>
<summary><b>FAQ</b></summary>
<br>

- **Is this official? Does it cost money?** No. DSH Go is a free, open-source community client built on DeepSeek Harness. Model requests go straight to whatever provider you configure and follow that provider's pricing.
- **Do I have to install the local engine?** No. You can connect to a computer over SSH, DSH Remote, or the Windows Desktop LAN gateway — even if DSH is not installed on that machine.
- **Can I hide modules I do not use?** Yes. Go to **Settings › Interface › Simple mode** to hide Companion Room, Tavern, Pets, Whale Island, or Community without deleting any data.
- **What about privacy and stats?** Model traffic only goes to your configured provider. Anonymous aggregate stats can be turned off anytime under **Settings › Privacy and sharing** (always off on HarmonyOS) and never include prompts, chats, keys, or files.

</details>

## Privacy and risks

AI outputs and tool calls can make mistakes or be misled by untrusted pages or files, and commands or phone control affect real data and accounts. Keep default safeguards on sensitive devices, check previews before sharing, and back up important files. Provided "as is" under LICENSE sections 15–17.

## License

- **Code:** Core is licensed under AGPL-3.0; `sdk/` and `examples/` are **MIT**.
- **Brand and assets:** The DSH Go name, logo, and mascots (Deepy and Whale girl) are not covered by AGPL-3.0; please use your own name and assets when shipping modified builds.

<p align="center"><sub>DSH Go is an unofficial community client and is not affiliated with or endorsed by DeepSeek.</sub></p>
