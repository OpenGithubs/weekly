# 两个 PR，先看哪一个？用 oss-triage 排个顺序

## 📌 项目信息

- **项目名称**：LarryHu0217/oss-triage
- **项目地址**：https://github.com/LarryHu0217/oss-triage
- **项目简介**：oss-triage 汇总 GitHub 拉取请求（PR）的自动化检查、评审和合并状态，帮你判断先看哪个 PR、下一步做什么。
- **项目图片**：[浏览器队列截图（虚构示例）](https://raw.githubusercontent.com/LarryHu0217/oss-triage/9627268c1a1fa8b10a47e09000bc09a21cde7679/triage-queue.png)

## ✍️ 推荐理由

看到队列里有四项自动化检查失败，你会马上去查日志，还是先处理另一项能很快做完的工作？

项目 README 记录了 [Stoa 贡献者的选择](https://github.com/LarryHu0217/oss-triage/issues/77#issuecomment-7998320880)。队列标出了四项失败，但贡献者决定先做一次很快就能完成的变基（rebase），再回头排查失败的任务。这个例子最能说明工具的价值：先把阻碍进度的具体原因摆出来，让人结合手头的时间决定处理顺序。

浏览器版无需安装或登录，一次最多可检查五个公开 PR 或议题链接。习惯用终端的开发者还可以用命令行版扫描整个仓库，找出多个 PR 共同遇到的检查故障。两种方式都只读。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | [项目 README](https://github.com/LarryHu0217/oss-triage#readme) |
| 演示地址 | [浏览器检查器（初始内容为虚构示例）](https://larryhu0217.github.io/LarryHu0217/oss-triage/) |
| 相关讨论 | [分享你会先处理哪个 PR](https://github.com/LarryHu0217/oss-triage/issues/77) |

## 🖼️ 项目图片

![虚构示例：example/factories 的 PR #81 通过了全部 28 项检查，但仍有合并冲突](https://raw.githubusercontent.com/LarryHu0217/oss-triage/9627268c1a1fa8b10a47e09000bc09a21cde7679/triage-queue.png)

## 💡 使用心得

建议把“检查是否通过”和“下一步能做什么”分开看。比如有些工作流需要维护者先操作。在 README 收录的 [oem 贡献者复测记录](https://github.com/LarryHu0217/oss-triage/pull/70#issuecomment-7892495574)中，三条工作流都在等待维护者处理，贡献者因此保留了原来的补丁。

## 接入或使用示例

**虚构示例**：打开浏览器演示，在队列中选择 `example/factories#81`。虽然 28 项检查全部通过，但这个 PR 与 `main` 有合并冲突。此时应先解决冲突，重新运行检查无法消除冲突。

换成自己的项目时，可以从同一仓库挑两个公开 PR，先选出你打算优先处理的那个，再把两个链接粘贴到检查器中，每行一个。对照队列给出的理由，看看哪条信息会改变你的选择。
