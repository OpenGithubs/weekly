# 开源项目推荐｜Agent Kanban

## 📌 项目信息

- **项目名称**：Agent Kanban
- **项目地址**：https://github.com/nickfast2025/agent-kanban
- **项目简介**：本地 Codex 看板，把多个聊天窗口里同一件事的相关记录串成时间线，按主题查看用量与推理强度建议。
- **项目图片**：https://raw.githubusercontent.com/nickfast2025/agent-kanban/v0.13.3/docs/board.png

## ✍️ 推荐理由

我是这个项目的作者。用 Codex 调试时，我常在同一窗口里来回聊几个问题，隔天又开新窗口做回归。搜索能找到「改好了」，但我更想知道当时测了什么、还有什么没测。

Agent Kanban 提供两种看法。对话卡保留整个窗口。主题卡只收录你挑出的相关轮次，可以跨窗口，也可以跳过中间无关的讨论。时间线上的每一步都能回看原文，改摘要不会改动聊天记录。

卡片还会根据可读的任务类型、验证、返工和用户反馈，建议下次提高、保持或降低推理强度。建议由本地规则生成，证据不足时不判档，是否调整由用户决定。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | [中文使用说明](https://github.com/nickfast2025/agent-kanban/blob/main/README.zh-CN.md) |
| 演示地址 | [免登录体验](https://nickfast2025.github.io/agent-kanban/?lang=zh-CN) |
| 许可 | [MIT](https://github.com/nickfast2025/agent-kanban/blob/main/LICENSE) |

## 🖼️ 项目图片

![虚构的菜单搜索问题，从修复到手机验证，四条记录来自两个窗口](https://raw.githubusercontent.com/nickfast2025/agent-kanban/v0.13.3/docs/timeline.png)

## 接入或使用示例

1. 在演示中打开「按对话」，看「点单页联调与上线检查」里交错出现的搜索和优惠券讨论。
2. 切到「按主题 → 菜单搜索 → 脉络与详情」。两段对话中的四条记录只留下了搜索问题。点「查看原文」核实手机端的测试结果。
3. 点「再省一点」，观察推理强度建议如何从 `high` 变为 `medium`，再点「撤销」恢复。

在线演示使用虚构数据。查看自己的历史需要在本机运行，依赖 Python 3.10+、Codex CLI 和可读取的本地会话记录。目前主要在 Windows 上验证。
