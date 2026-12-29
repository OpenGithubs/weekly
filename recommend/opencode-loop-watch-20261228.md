# OpenCode 改到一半卡住了，怎样带着失败的测试继续？Loop Watch

## 📌 项目信息

- **项目名称**　opencode-loop-watch
- **项目地址**　https://github.com/shengtenghou4-star/opencode-loop-watch
- **项目简介**　给 OpenCode v2 增加一条 `/loop-recover` 命令，在原会话里接着处理未完成的修改。

## ✍️ 推荐理由

我是这个 MIT 开源插件的作者。最让我头疼的一种中断是，测试已经写进文件，失败原因却留在十几屏之前。新开一个会话，往往要从头解释改过什么、卡在哪里。

Loop Watch 会把工作区差异、反复读取的文件和最近一次观察到的失败测试片段带回当前会话。可以先看出错的位置，再决定下一步该改什么。

## 🔗 相关链接

| 内容 | 链接 |
|---|---|
| 安装与用法 | [OpenCode v2 快速开始](https://github.com/shengtenghou4-star/opencode-loop-watch#install-for-opencode-v2) |
| 中文演示 | [中断后接着修复 tqdm 的历史问题](https://shengtenghou4-star.github.io/stories/loop-zh.html) |
| 实验条件 | [测试说明与复现步骤](https://github.com/shengtenghou4-star/opencode-loop-watch#real-repository-recovery) |

## 🖼️ 项目图片

![终端实录，OpenCode 在原会话中恢复并重新运行测试](https://raw.githubusercontent.com/shengtenghou4-star/opencode-loop-watch/main/demo/tui-recovery.gif)

## 💡 使用心得

实录来自 Windows 上的 OpenCode 2.4.6。为了能重复测试，脚本在模型写入测试、观察到失败并两次读取目标文件后，故意让一次响应停住。恢复后，两个历史案例都保留了先前的修改，通过了对应回归测试和独立检查。这只说明这两次受控实验的结果。

## 接入或使用示例

按仓库说明安装并重新打开 OpenCode。任务中断后，在原会话输入 `/loop-recover`，也可以从命令面板选择 **Recover this session**。恢复时展示的是之前记录的错误。修复后仍要重跑测试，以最新输出为准。
