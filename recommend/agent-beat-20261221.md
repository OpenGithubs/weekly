# 从报表找回 AI 做过的选择，换个方案再算一次：agent-beat

## 📌 项目信息

- **项目名称**：DrizzleGig/agent-beat
- **项目地址**：https://github.com/DrizzleGig/agent-beat
- **项目简介**：本地记录 AI 编程助手提交的选项、依据和文件变化，支持从文件追溯决定、预览改选影响和对照两条路线的结果。
- **项目图片**：https://raw.githubusercontent.com/DrizzleGig/agent-beat/main/.github/media/fork-zh.gif

## ✍️ 推荐理由

我是项目作者。写汇总脚本时，一行类型转换就能让两种商品变成一种。把商品编号 `00127` 和 `127` 转成整数，销量从两行变成一行，检查销量总和的测试依然通过。

agent-beat 把这类选择和它影响的文件一起记录下来。发现报表有问题，可以按文件查到当初的备选方案，先预览会撤回哪些决定、恢复哪些文件，再保留原路线，从那个选择重新开始。新旧路线共用一个工作目录，可以对照登记过的结果。

项目采用 MIT 许可证，提供命令行、浏览器面板和 MCP 服务。接入宿主后，写入前的检查只覆盖宿主转交的受支持操作。账本可能保留完整文件快照，使用时要把 `.agent-beat/` 排除在版本控制之外。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 中文说明 | [安装、试用和接入方式](https://github.com/DrizzleGig/agent-beat/blob/main/README.zh-CN.md) |
| 示例源码 | [商品编号与销量汇总](https://github.com/DrizzleGig/agent-beat/blob/main/examples/fork-demo.js) |
| 使用文档 | [分步执行与结果对照](https://github.com/DrizzleGig/agent-beat/blob/main/docs/execution-and-results.md) |

## 🖼️ 项目图片

![保留原编号后，100 件拆成了两个商品的 40 件和 60 件](https://raw.githubusercontent.com/DrizzleGig/agent-beat/main/.github/media/fork-zh.gif)

## 接入或使用示例

用 Git 和 Node.js 20+ 在交互式终端运行以下命令。示例在临时目录里用脚本生成报表，无需安装依赖或配置模型密钥。

```sh
git clone https://github.com/DrizzleGig/agent-beat.git
cd agent-beat
npm run demo:fork
```

按提示输入 `auto`，查看合并后的报表。核对临时项目的回退预览后输入 `revert d-0001`，再依次输入 `2` 和 `yes`。终端会显示两种商品分别售出 40 件和 60 件，以及改选前后的两条路线。
