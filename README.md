# Codex on Lark · Codex Connect

**在飞书（Feishu / Lark）里使用电脑上的 [OpenAI Codex](https://github.com/openai/codex)，支持远程任务、实时进度卡片和审批。**

[English](README.en.md)

**[Codex on Lark（原 CC Connect Next）](https://github.com/timmyagentic/codex-on-lark)** 是一个开源项目，连接电脑上的 Codex 与飞书/Lark，也支持其他聊天平台及编码智能体。Codex Connect 是便于发现主项目的历史搜索入口，不是另一个软件包或官方集成。

- [Codex on Lark 官网](https://codex-on-lark.timmyagentic.si/)
- [GitHub 主仓库与发布版本](https://github.com/timmyagentic/codex-on-lark)
- [飞书机器人安装与配置指南](https://codex-on-lark.timmyagentic.si/docs)

所有代码、发布版本和 Issue 都在主仓库。安装命令仍为 `npm install -g cc-connect-next`。

## 为什么适合 Codex 用户

- 🧵 **原生 mid-turn steering** — 通过 Codex app-server 后端（stdio）驱动，任务进行中发来的新消息会经 Codex 原生 `turn/steer` 并入*同一个* turn，不会另起 `codex exec` 进程，也不用排队等待。
- 🔒 **隐私优先的进度卡片** — 在飞书上，一次 agent turn 全程停留在同一张原生 Card 2.0 卡片里：`⏳ 思考中 → ⏳ 调用工具 → ✍️ 回答中 → ✅ 完成`，最终答案打字机流式输出。卡片只显示匿名的进度计数；推理内容、工具名称、输入参数和工作目录永远不会发给平台。
- 🥇 **深度飞书集成** — 飞书是基准平台，行为由可执行的回答卡片契约约束：真正能通知到人的 @、话题级工作区与上下文回填、双重门禁的引用文件访问、交互式权限卡片。详见[飞书是一等公民](https://github.com/timmyagentic/codex-on-lark/blob/main/docs/feishu.md)。
- 📱 **15 个聊天平台** — 飞书/Lark、Telegram、Slack、Discord、钉钉、企业微信、微信、LINE、QQ 等。一个守护进程托管多个项目，每个项目绑定自己的代码目录、智能体和平台。
- 🛠️ **面向日常使用的配套** — `doctor` 诊断、launchd/systemd/Windows 守护进程、带校验和的自更新、语音输入输出、定时任务与 webhook、五种语言的完整 i18n。

## 快速开始

```bash
# 1. 安装（macOS / Linux / Windows，amd64 和 arm64）
npm install -g cc-connect-next

# 2. 生成初始配置，然后把一个项目指向 Codex
cc-connect-next            # 生成 ~/.cc-connect-next/config.toml 并给出引导
```

`~/.cc-connect-next/config.toml` 中最小的 Codex 项目配置：

```toml
[[projects]]
name = "my-project"

[projects.agent]
type = "codex"

[projects.agent.options]
work_dir = "/path/to/project"

[[projects.platforms]]
type = "telegram"   # 或 feishu、slack、discord、dingtalk 等
```

然后验证并运行：

```bash
cc-connect-next doctor
cc-connect-next
```

飞书用户可以用交互式的 `cc-connect-next feishu setup`，内置推荐的应用配置档。完整文档：[安装](https://github.com/timmyagentic/codex-on-lark/blob/main/INSTALL.md) · [使用指南](https://github.com/timmyagentic/codex-on-lark/blob/main/docs/usage.zh-CN.md) · [飞书配置](https://github.com/timmyagentic/codex-on-lark/blob/main/docs/feishu.md)。

## 不止 Codex

同一个程序、同一份配置还可以驱动 Claude Code、Cursor、Gemini CLI、OpenCode、iFlow、Qoder，以及任何兼容 [ACP](https://agentclientprotocol.com/) 的智能体 —— 改一行 `type =` 即可切换。

## 声明

Codex on Lark 是独立的社区项目，**与 OpenAI 无关，也未获其背书**；"Codex" 是 OpenAI 的产品。本项目是 CC Connect 的独立衍生项目，保留上游 MIT 许可和归属。与原版并存的方式见[迁移说明](https://github.com/timmyagentic/codex-on-lark/blob/main/docs/migration.zh-CN.md)。

## 许可证

[MIT](LICENSE)
