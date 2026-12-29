# Codex on Lark · Codex Connect

**在飞书（Feishu / Lark）里远程使用电脑上的 Codex。** 支持实时进度卡片、话题会话、执行中追加指令和交互式审批。

[English](README.en.md)

[Codex on Lark（原 CC Connect Next）](https://github.com/timmyagentic/codex-on-lark) 是独立的 MIT 开源项目，Codex Connect 是主项目的历史搜索入口，不是另一个软件包或官方集成。代码、正式发行、测试版、Issue 和 PR 都在主仓库。

- [官网](https://codex-on-lark.timmyagentic.si/)
- [主仓库](https://github.com/timmyagentic/codex-on-lark)
- [飞书/Lark 接入指南](https://codex-on-lark.timmyagentic.si/docs)
- [AI / Agent 产品参考](https://codex-on-lark.timmyagentic.si/llms.txt)

## 为什么适合 Codex 用户

- Codex 在本机执行，飞书/Lark 通过长连接接入，无需公网 IP 或反向代理；电脑及服务需要保持在线。
- Codex app-server 在支持的配置下可将追加要求并入当前任务。exec 或排队模式可能在后续回合处理。
- 飞书原生卡片显示实时进度，隐藏中间推理和工具参数；话题隔离、群聊补读及聊天内审批由实际配置和权限决定。
- 工具本身按 MIT 许可免费，不提供独立模型服务；模型与聊天平台的费用另计。

## 发布通道与旧适配器

- [v0.4.0 稳定版](https://github.com/timmyagentic/codex-on-lark/releases/tag/v0.4.0)：保留旧 Agent 和 IM 适配器。需要旧组合的用户应停留在此版本，并查看 [v0.4.0 文档](https://github.com/timmyagentic/codex-on-lark/tree/v0.4.0/docs)。
- [v0.5 Beta](https://github.com/timmyagentic/codex-on-lark/releases)：专注 Codex（app_server / exec）与飞书 / Lark 双域，不再支持其他 Agent 或 IM 平台。

## 快速开始

先在本机安装、登录 Codex CLI，确认 Node.js/npm 可用。

新包目前默认安装 v0.5 测试版。接入时需要官方 lark-cli 和内置 Skills。已有安装请沿用原命令升级，不要重复安装。首次安装请在项目目录执行以下命令。

```sh
npm install -g codex-on-lark@beta
codex-on-lark feishu setup
```

按提示扫码并完成必要授权，核对目标机器人在线并收到真实私聊回复。不要重复启动或覆盖已有服务、配置与机器人。只有原本使用旧包的用户才应按以下方式回退到稳定版。等任务结束后执行 `npm install -g cc-connect-next@0.4.0`（或使用对应发行包），然后重启服务。`/upgrade stable` 不会自动降级。

## 声明

Codex on Lark 源自 CC Connect，保留上游 MIT 许可与归属。它与 OpenAI 或飞书 / Lark 无官方关联或背书；"Codex" 是 OpenAI 的产品。详见[主仓许可证](https://github.com/timmyagentic/codex-on-lark/blob/v0.4.0/LICENSE)和[历史迁移说明](https://github.com/timmyagentic/codex-on-lark/blob/v0.4.0/docs/migration.zh-CN.md)。

[MIT](LICENSE)
