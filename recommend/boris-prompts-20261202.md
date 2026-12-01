# 按 Claude Code 作者方法写高命中提示词：Boris Prompts

## 📌 项目信息

- **项目名称**：LingyiChen-AI/boris-prompts
- **项目地址**：https://github.com/LingyiChen-AI/boris-prompts
- **项目简介**：将 Claude Code 作者 Boris 的提示词方法论封装为通用 Agent Skill，兼容 Claude Code、Codex、Cursor 等 50+ 工具，帮你写出简短高效的提示词。

## ✍️ 推荐理由

很多人写 AI 编程或大模型提示词时习惯堆砌一大段模板套话，反而稀释了关键指令。Boris Prompts 提炼自 Claude Code 作者 Boris 在「Pro Tips & Tricks」分享中的核心实践原则，将其封装成一个轻量级 Agent Skill：强调「短胜过长」（两句话往往胜过一屏长文）、先做计划再写代码、直接指路现有代码而不是重复描述整个仓库，以及给模型提供测试/截图/lint 等自我验证反馈回路。

当你的需求不够清晰时，这个 Skill 最多只追问 1~3 个高信息量的问题，随后直接输出简短、结构干净、可直接复制执行的提示词，适用于 Claude、ChatGPT、Gemini、Cursor、Codex 等各类大模型与编程助手，并支持通过 `npx skills` 一行命令安装。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 项目介绍页 | https://lingyichen-ai.github.io/boris-prompts/ |
| 方法论原始推文 | https://x.com/Etudecn/status/2057238154701426726 |
| skills CLI | https://github.com/vercel-labs/skills |

## 💡 使用心得

- **特别适合做复杂任务前的「需求收敛」**：当你脑子里只有模糊想法、不知道怎么给 AI 派活时，先让 Boris Prompts 问你两三个关键问题，整理出来的简短指令往往比自己写一页需求文档命中率更高。
- **配合持久上下文文件效果最佳**：超过五行的长期规范放到项目 `CLAUDE.md` / `GEMINI.md` 中，每次对话只保留聚焦当前任务的简短指令。

## 接入或使用示例

```bash
# 使用 skills CLI 安装（支持 Claude Code、Codex、Cursor 等 50+ Agent）
npx skills add LingyiChen-AI/boris-prompts --skill boris-prompts
```

安装完成后重启 Agent 或新开会话，直接输入「帮我写个提示词……」即可自动触发。
