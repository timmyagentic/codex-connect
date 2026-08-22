# Codex Connect

**在飞书、Telegram、Slack、Discord 等 15 个聊天平台上，远程驱动跑在你自己电脑上的 [OpenAI Codex](https://github.com/openai/codex)。**

[English](README.md)

Codex Connect 是 [**cc-connect-next**](https://github.com/timmyagentic/cc-connect-next) 面向 Codex 用户的入口。虽然名字里带着历史遗留的 "cc"，但 cc-connect-next 并不只服务 Claude Code：它是一个单文件 Go 程序，支持 **14 种编码智能体**，而 Codex 是其中支持最完善的后端之一。

> 所有代码、发布版本和 issue 都在主仓库：**[timmyagentic/cc-connect-next](https://github.com/timmyagentic/cc-connect-next)**。本仓库的存在是为了让搜索 Codex 的用户找到它。

## 为什么适合 Codex 用户

- 🧵 **原生 mid-turn steering** — 通过 Codex app-server 后端（stdio）驱动，任务进行中发来的新消息会经 Codex 原生 `turn/steer` 并入*同一个* turn，不会另起 `codex exec` 进程，也不用排队等待。
- 🔒 **隐私优先的进度卡片** — 在飞书上，一次 agent turn 全程停留在同一张原生 Card 2.0 卡片里：`⏳ 思考中 → ⏳ 调用工具 → ✍️ 回答中 → ✅ 完成`，最终答案打字机流式输出。卡片只显示匿名的进度计数；推理内容、工具名称、输入参数和工作目录永远不会发给平台。
- 🥇 **同类工具里最深的飞书集成** — 飞书是基准平台，行为由可执行的回答卡片契约约束：真正能通知到人的 @、话题级工作区与上下文回填、双重门禁的引用文件访问、交互式权限卡片。详见[飞书是一等公民](https://github.com/timmyagentic/cc-connect-next/blob/main/README.zh-CN.md#-飞书是一等公民)。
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

飞书用户可以用交互式的 `cc-connect-next feishu setup`，内置推荐的应用配置档。完整文档：[安装](https://github.com/timmyagentic/cc-connect-next/blob/main/INSTALL.md) · [使用指南](https://github.com/timmyagentic/cc-connect-next/blob/main/docs/usage.md) · [飞书配置](https://github.com/timmyagentic/cc-connect-next/blob/main/docs/feishu.md)。

## 不止 Codex

同一个程序、同一份配置还可以驱动 Claude Code、Cursor、Gemini CLI、OpenCode、iFlow、Qoder，以及任何兼容 [ACP](https://agentclientprotocol.com/) 的智能体 —— 改一行 `type =` 即可切换。

## 声明

Codex Connect 是独立的社区项目，**与 OpenAI 无关，也未获其背书**；"Codex" 是 OpenAI 的产品。本项目同样独立于官方 CC Connect 项目 —— cc-connect-next 与其并存的方式见[迁移说明](https://github.com/timmyagentic/cc-connect-next/blob/main/docs/migration.md)。

## 许可证

[MIT](LICENSE)
