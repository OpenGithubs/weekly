# 项目短标题:harmony-next.skills，让 AI 编程助手先查鸿蒙文档再写代码

## 📌 项目信息

- **项目名称**：linhay/harmony-next.skills
- **项目地址**：https://github.com/linhay/harmony-next.skills
- **项目简介**：面向 Codex、Claude Code 和 Gemini CLI 等 AI 编程助手的 HarmonyOS NEXT 技能包，提供可离线检索的开发文档、工具脚本和最小工程模板。

## ✍️ 推荐理由

让 AI 助手写鸿蒙代码时，一个常见问题是它给出的 API 和项目 SDK 版本对不上。`harmony-next.skills` 把 ArkTS、ArkUI、Ability 和 NDK 参考整理成可按 Kit 或开发任务查找的本地 Markdown。查资料不需要联网。参考范围涵盖 API 12 至 26，其中 API 26 收录了 DevEco Studio 的声明快照，可用来核对类型和函数签名。

除了查 API，仓库还提供 DevEco Studio 调试、模拟器操作和 Profiler 性能分析的文档与脚本。如果要验证一个小改动，可以复制 Empty Ability 模板，用本机的鸿蒙工具链构建 HAP，再通过 `hdc` 安装到模拟器，用 `uitest` 截图或查看布局。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | [使用说明](https://github.com/linhay/harmony-next.skills/blob/master/README.md) · [技能入口](https://github.com/linhay/harmony-next.skills/blob/master/harmony-next/SKILL.md) |
| 相关讨论 | [周刊投稿 Issue #116](https://github.com/OpenGithubs/weekly/issues/116) |

## 接入或使用示例

```bash
npx skills add linhay/harmony-next.skills --skill harmony-next
```

安装后，可以这样问助手：「我要在 ArkUI 列表滚动到底时加载下一页。先查本地文档，告诉我 `List.onReachEnd` 在什么情况下会触发，再给出避免重复请求的写法，并附上参考文档路径。」
