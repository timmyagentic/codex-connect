# Codex Connect

**Drive [OpenAI Codex](https://github.com/openai/codex) running on your own machine — from Feishu, Telegram, Slack, Discord, and 11 more chat platforms.**

[中文文档](README.md)

Codex Connect is the Codex-focused entry point for [**cc-connect-next**](https://github.com/timmyagentic/cc-connect-next) — a single Go binary that bridges the coding agents on your machine to the chat app already in your pocket. Despite the historical "cc" in its name, cc-connect-next is not limited to Claude Code: it speaks to **14 coding agents**, and Codex is one of its best-supported backends.

> All code, releases, and issues live in the main repository: **[timmyagentic/cc-connect-next](https://github.com/timmyagentic/cc-connect-next)**. This repository exists so that Codex users can find it.

## Why use it with Codex

- 🧵 **Native mid-turn steering** — Codex is driven through its app-server backend over stdio, so messages sent while a turn is running join the *same* turn via Codex's native `turn/steer`. No second `codex exec` process, no queue-and-wait.
- 🔒 **Privacy-first progress cards** — on Feishu, one agent turn stays in one native Card 2.0 message: `⏳ thinking → ⏳ calling tools → ✍️ answering → ✅ done`, with typewriter streaming. Only anonymous progress counts are rendered; reasoning text, tool names, inputs, and workdir details are never sent to the platform.
- 🥇 **The deepest Feishu/Lark integration in this space** — Feishu is the reference platform, specified by an executable answer-card contract: mentions that genuinely notify, topic-scoped workspaces with context backfill, double-gated quoted-file access, and interactive permission cards. Details: [Feishu as a first-class platform](https://github.com/timmyagentic/cc-connect-next/blob/main/README.en.md#-feishu-as-a-first-class-platform).
- 📱 **15 chat platforms** — Feishu/Lark, Telegram, Slack, Discord, DingTalk, WeCom, WeChat, LINE, QQ, and more. One daemon hosts multiple projects, each binding a code directory to its own agent and platforms.
- 🛠️ **Production niceties** — `doctor` diagnostics, launchd/systemd/Windows daemon, self-updating installs with checksum verification, voice in/out, cron & webhooks, i18n in five languages.

## Quick start

```bash
# 1. Install (macOS / Linux / Windows, amd64 & arm64)
npm install -g cc-connect-next

# 2. Create the starter config, then point a project at Codex
cc-connect-next            # writes ~/.cc-connect-next/config.toml and guides you
```

Minimal Codex project in `~/.cc-connect-next/config.toml`:

```toml
[[projects]]
name = "my-project"

[projects.agent]
type = "codex"

[projects.agent.options]
work_dir = "/path/to/project"

[[projects.platforms]]
type = "telegram"   # or feishu, slack, discord, dingtalk, ...
```

Then verify and run:

```bash
cc-connect-next doctor
cc-connect-next
```

For Feishu there is an interactive `cc-connect-next feishu setup` with a recommended app profile. Full documentation: [Install](https://github.com/timmyagentic/cc-connect-next/blob/main/INSTALL.md) · [Usage guide](https://github.com/timmyagentic/cc-connect-next/blob/main/docs/usage.md) · [Feishu setup](https://github.com/timmyagentic/cc-connect-next/blob/main/docs/feishu.md).

## Not just Codex

The same binary and config also drive Claude Code, Cursor, Gemini CLI, OpenCode, iFlow, Qoder, and any [ACP-compatible](https://agentclientprotocol.com/) agent — switch by changing one `type =` line.

## Disclaimer

Codex Connect is an independent community project. It is **not affiliated with or endorsed by OpenAI**; "Codex" is a product of OpenAI. It is also unrelated to the official CC Connect project — see the [migration notes](https://github.com/timmyagentic/cc-connect-next/blob/main/docs/migration.md) for how cc-connect-next coexists with it.

## License

[MIT](LICENSE)
