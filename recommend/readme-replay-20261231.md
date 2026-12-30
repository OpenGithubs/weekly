# 中英文 README 都写了三步，第二步却不同 · Readme Replay

## 📌 项目信息

- **项目名称**：jsksjosk199-lang/readme-replay
- **项目地址**：https://github.com/jsksjosk199-lang/readme-replay
- **项目简介**：在浏览器里对照两份文档的命令顺序，也可以在本机复跑两个 Git 版本的示例，核对实际输出。
- **项目图片**：https://raw.githubusercontent.com/jsksjosk199-lang/readme-replay/3e438f85581a90785149ed644b7b4aedfdc8509e/docs/quickstarts-zh.png

## ✍️ 推荐理由

维护双语文档时，两边的安装步骤一样多，也可能把读者带到不同的地方。Stashpad 的[英文快速入门](https://github.com/laaielichter/Stashpad/blob/f6ab4e37d36da51ba65ea10fa4bb53cfab8861f0/README.md#L23-L25)和[旧版中文说明](https://github.com/laaielichter/Stashpad/blob/f6ab4e37d36da51ba65ea10fa4bb53cfab8861f0/docs/README.zh-CN.md#L16-L18)各有三条命令。第二步，英文用 `stashpad connect` 预览配置改动，中文还在教读者用 `stashpad setup`。我参与更新的中文说明已经随 [Stashpad v0.9.1](https://github.com/laaielichter/Stashpad/releases/tag/v0.9.1) 发布。

我是 Readme Replay 的维护者。打开[修复前后对照](https://jsksjosk199-lang.github.io/readme-replay/?lang=zh#translations)，可以切换两版中文说明，也可以把自己的两组命令贴进去，看看差异从第几步开始。这个页面在浏览器里处理文字，不上传，也不运行命令。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | [按顺序核对两份快速入门](https://github.com/jsksjosk199-lang/readme-replay/blob/3e438f85581a90785149ed644b7b4aedfdc8509e/docs/compare-readmes.md#按顺序核对快速入门) |
| 演示地址 | [中英文命令对照](https://jsksjosk199-lang.github.io/readme-replay/?lang=zh#translations) |
| 相关讨论 | [Stashpad 中文快速入门修复](https://github.com/laaielichter/Stashpad/pull/299) |

## 🖼️ 项目图片

[![两份 Stashpad 快速入门各有三步，第 2 步分别是 stashpad connect 和 stashpad setup](https://raw.githubusercontent.com/jsksjosk199-lang/readme-replay/3e438f85581a90785149ed644b7b4aedfdc8509e/docs/quickstarts-zh.png)](https://jsksjosk199-lang.github.io/readme-replay/?lang=zh#translations)

## 💡 使用心得

两边都是三步，光数行数就会漏掉这处差异。点截图，切换到「正式版 v0.9.1」，就能看到三步都已对齐。如果要在终端复跑，先审阅命令和依赖，尤其是会修改配置的 `stashpad connect --yes`。

## 接入或使用示例

在 Readme Replay 的源码仓库根目录，用 Python 3.10 以上版本和 Git 运行以下两条对照命令。

```sh
python examples/compare_readmes.py --steps "Try it" "安装"
python examples/compare_readmes.py --steps "Try it" "单文件试跑"
```

第一条对照两份安装说明，输出 `MATCH`。第二条故意选了不同章节，输出 `DIFFER` 并指出第一个差异，退出码为 1。两条都只读 Git 中已提交的文档。

作者自荐。项目开发、示例复验和本文整理均有 OpenAI Codex 协助。
