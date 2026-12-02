# 用 Claude Code 从零做出 AI 漫剧平台全过程：Vibe Coding

## 📌 项目信息

- **项目名称**：LingyiChen-AI/vibe-coding
- **项目地址**：https://github.com/LingyiChen-AI/vibe-coding
- **项目简介**：一份带完整截图与提示词的 Vibe Coding 实战记录，全景复盘如何用 Claude Code 在约 45 分钟内从零搭出开源 AI 漫剧平台初版并持续迭代。
- **项目图片**：https://lingyichen-ai.github.io/vibe-coding/img/01.webp

## ✍️ 推荐理由

市面上讲 AI 编程技巧的文章很多，但从 0 到 1 完整公开真实开源项目全流程的实战记录并不多见。这份仓库记录了近 2,000 Stars 开源项目 **AI Comic Builder** 的完整 Vibe Coding 诞生历程：从最初只给一句方向让 AI 产出技术选型与系统设计文档，到借助 `superpowers` 制定并自审执行计划、使用子代理驱动按模块自动开发与逐个 commit（约 45 分钟完成可运行初版），再到截图反馈修 Bug、用 `ui-ux-pro-max` 经过 3 轮对话重做全站 UI，以及后续多模型接入、用户隔离等迭代全过程。

每一步都保留了当时真实的对话提示词、Git Commit 记录与界面对比动图，并附带一份精选的 9 个高实用度 Agent Skill 清单（含 `superpowers`、`frontend-design`、`planning-with-files`、`skill-creator` 等及安装命令），仓库目前已获得 710+ Stars，非常适合想把 AI 编程从「写代码片段」升级为「端到端做完整产品」的开发者参考。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 项目介绍页 | https://lingyichen-ai.github.io/vibe-coding/ |
| 实践成果仓库 | https://github.com/LingyiChen-AI/AIComicBuilder |
| 搭配使用的 superpowers | https://github.com/obra/superpowers |

## 🖼️ 项目图片

![经过 3 轮 UI 优化后的最终效果](https://lingyichen-ai.github.io/vibe-coding/img/02.gif)

![AI 生成的技术选型与系统设计文档](https://lingyichen-ai.github.io/vibe-coding/img/03.webp)

![AI 生成的执行计划](https://lingyichen-ai.github.io/vibe-coding/img/04.webp)

![按功能模块自动提交的 Git 日志](https://lingyichen-ai.github.io/vibe-coding/img/05.webp)

## 💡 使用心得

- **先写设计文档和计划再让 AI 动代码**：把需求、架构与任务拆解在文档里确认清楚，后续子代理按计划逐个模块实现并 commit，出错率和返工率会大幅下降。
- **修前端 Bug 与改 UI 直接喂截图**：相比用文字描述「按钮歪了、配色太丑」，直接截屏贴给 AI 并配合专门的 UI Skill 迭代 2~3 轮，效果立竿见影。

## 接入或使用示例

可直接在线浏览仓库 [README.md](https://github.com/LingyiChen-AI/vibe-coding) 按阶段复盘每一步提示词与截图，或克隆到本地对照其中的 9 个推荐 Skill 配置自己的 Claude Code 工作流：

```bash
git clone https://github.com/LingyiChen-AI/vibe-coding.git
```
