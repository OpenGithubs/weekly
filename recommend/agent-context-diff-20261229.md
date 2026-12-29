# 同一个提交，换个工作树怎么少了一条指令？Agent Context Diff

## 📌 项目信息

- **项目名称**：agent-context-diff
- **项目地址**：https://github.com/shengtenghou4-star/agent-context-diff
- **项目简介**：对比两个工作目录里 Codex 项目指令的来源、截断和内容指纹。

## ✍️ 推荐理由

我是作者。Git 显示两个目录都在同一个提交，但主目录有一条本地测试要求，工作树里却看不到。我在两个检出目录先对照一次，然后只在主目录加一份未跟踪的 `AGENTS.override.md`，最后让两边都放上相同文件。三次退出码是 0、2、0。

## 🔗 相关链接

[启动记录样本](https://github.com/shengtenghou4-star/agent-context-diff/tree/main/examples/worktree) · [复现说明](https://github.com/shengtenghou4-star/agent-context-diff#replay-the-worktree-demo)

## 🖼️ 项目图片

![对比两份启动记录并补齐覆盖文件](https://raw.githubusercontent.com/shengtenghou4-star/agent-context-diff/main/examples/worktree/worktree.gif)

## 💡 使用心得

先检查哪一层文件被选中，再看读进去了多少字节。工具只核对启动时的项目指令，不能证明模型遵守了哪一条。本文使用 Codex 协助复测和整理。

## 接入或使用示例

在仓库根目录，用 Node.js 回放变化和恢复两个阶段。第一条预期退出 2，第二条预期退出 0。

```sh
node cli.mjs handoff examples/worktree/checkout.json examples/worktree/worktree.json
node cli.mjs handoff examples/worktree/checkout.json examples/worktree/restored.json
```
