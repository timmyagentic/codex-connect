# Codex on Lark · Codex Connect

**Run Codex on your own computer from Lark or Feishu.** Supports live progress cards, topic sessions, mid-turn instructions, and interactive approvals.

[中文文档](README.md)

[Codex on Lark (formerly CC Connect Next)](https://github.com/timmyagentic/codex-on-lark) is an independent MIT-licensed open-source project. Codex Connect is its historical discovery entry, not another package or official integration. Source code, releases, issues and PRs are in the main repository.

- [Official website](https://codex-on-lark.timmyagentic.si/?lang=en)
- [Main repository](https://github.com/timmyagentic/codex-on-lark)
- [Lark / Feishu setup guide](https://codex-on-lark.timmyagentic.si/docs?lang=en)
- [AI / Agent product reference](https://codex-on-lark.timmyagentic.si/llms.txt)

## Why use it with Codex?

- Codex runs on your computer; Lark/Feishu connects over a long-lived connection. No public IP or reverse proxy is required. Keep the host and service online.
- Codex app-server can steer an active turn in supported configurations. Exec or queue mode may process follow-ups as later turns.
- Native cards show progress while hiding intermediate reasoning and tool arguments. Topic isolation, group context and in-chat approvals depend on the actual version, configuration and permissions.
- The bridge is free under MIT and does not provide an AI model; model-provider or chat-platform fees are separate.

## Release channels and legacy adapters

- [v0.4.0 stable](https://github.com/timmyagentic/codex-on-lark/releases/tag/v0.4.0) retains legacy agent and messaging adapters. Existing users who need those combinations should stay on this version and use [v0.4.0 docs](https://github.com/timmyagentic/codex-on-lark/tree/v0.4.0/docs).
- [v0.5 beta](https://github.com/timmyagentic/codex-on-lark/releases) focuses exclusively on Codex (app_server / exec) and Feishu/Lark (both regional domains). Other agents and chat apps are no longer supported.

## Quick start

Install and sign in to the local Codex CLI, and ensure Node.js/npm are available.

New installations currently default to the v0.5 beta and require the official lark-cli with built-in Skills. For an existing installation, update in place using its original command. For a new installation, run these commands in your project directory.

```sh
npm install -g codex-on-lark@beta
codex-on-lark feishu setup
```

Scan and complete the required authorization, check the target bot is online and verify a real direct-message task. Preserve existing services, configuration and bot bindings. For an existing `cc-connect-next` installation only, roll back with `npm install -g cc-connect-next@0.4.0` (or the matching standalone release) and restart the service after active tasks finish. `/upgrade stable` does not automatically downgrade.

## Disclaimer

Codex on Lark is an independent derivative of CC Connect, retaining upstream MIT licensing and attribution. It is not affiliated with or endorsed by OpenAI or Lark/Feishu; "Codex" is a product of OpenAI. See the [license](https://github.com/timmyagentic/codex-on-lark/blob/v0.4.0/LICENSE) and [migration notes](https://github.com/timmyagentic/codex-on-lark/blob/v0.4.0/docs/migration.md).

[MIT](LICENSE)
