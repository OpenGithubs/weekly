# 把代码发给 AI 之前先换掉密钥，拿到回复再换回来：PasteShield

## 📌 项目信息

- **项目名称**：963239327/pasteshield-secret-sanitizer（作者自荐，核心部分 MIT）
- **项目地址**：https://github.com/963239327/pasteshield-secret-sanitizer
- **项目简介**：VS Code 扩展和命令行工具，在本机把代码、日志和 `.env` 里的密钥换成占位符再发给 AI，拿到回复后一键换回真实值。
- **项目图片**：https://raw.githubusercontent.com/963239327/pasteshield-secret-sanitizer/v1.2.31/assets/editor-demo.gif

## ✍️ 推荐理由

让 AI 帮忙查报错时，最顺手的做法是把 `.env` 和日志一起贴过去，密钥也就跟着发出去了。手动改成 `***` 又会遇到另一个麻烦：AI 分不清两处 `***` 是不是同一个值，改好的代码拿回来还得一处处填。

PasteShield 用带编号的占位符解决这件事。同一个密钥出现两次，两处都是 `<OPENAI_KEY_1>`，AI 看得出它们是同一个值。对应关系只存在本机，拿到回复后按一次快捷键就能还原。

AI 编程助手会自己去读 `.env`，这时没有「粘贴」这一步。所以它还提供 Claude Code、Codex、Cursor、Gemini CLI、Copilot CLI 和 OpenCode 的 Hook。各家能做到的程度不同：在 Claude Code 里，模型读到的是占位符，写回文件时再换成真实值；Cursor 的 Hook 改不了内置工具的输出，只能直接拒绝读取含密钥的文件。

它靠规则和随机性检测来识别，格式特殊的密钥可能漏掉，重要内容发送前还是要自己看一眼。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 网页试用（不用安装，请用假密钥） | https://963239327.github.io/craftleaf-studio/extensions/pasteshield/?ref=opengithubs |
| VS Code 商店 | https://marketplace.visualstudio.com/items?itemName=craftleaf-studio.pasteshield-ai-secret-sanitizer&utm_source=opengithubs |
| Open VSX（Cursor、Windsurf、VSCodium） | https://open-vsx.org/extension/craftleaf-studio/pasteshield-ai-secret-sanitizer |
| Hook 的安装和各家差异（英文） | https://github.com/963239327/pasteshield-secret-sanitizer/blob/v1.2.31/README.md |

## 🖼️ 项目图片

![在 VS Code 里把 .env 的假密钥换成占位符，再把 AI 的回复还原](https://raw.githubusercontent.com/963239327/pasteshield-secret-sanitizer/v1.2.31/assets/editor-demo.gif)

## 💡 使用心得

在 VS Code 里选中代码，按 `Cmd+Alt+C`（Windows 是 `Ctrl+Alt+C`）复制打码后的版本，贴给 AI；复制回复后回到编辑器按 `Cmd+Alt+V`（`Ctrl+Alt+V`），粘贴出来的就是真实值。界面目前是英文。

核心功能免费。自定义规则、公司内部域名和多文件打包属于 Pro，9 美元买断。

## 接入或使用示例

先看一遍完整过程，只需要 Git 和 Node.js，没有其他依赖，用的是内置的假密钥：

```sh
git clone --depth 1 --branch v1.2.31 https://github.com/963239327/pasteshield-secret-sanitizer.git
cd pasteshield-secret-sanitizer
node bin/pasteshield-cli.js demo
```

打码后的部分是这样：

```text
OPENAI_API_KEY=<OPENAI_KEY_1>
GITHUB_DEPLOY_TOKEN=<GITHUB_TOKEN_1>
DATABASE_URL="<DB_URI_1>"
ONCALL_ALERT_EMAIL=<EMAIL_1>
```

换成自己的文件：

```sh
node bin/pasteshield-cli.js sanitize .env --vault vault.json > safe.txt
node bin/pasteshield-cli.js restore safe.txt --vault vault.json
```

`vault.json` 里是真实密钥，不要提交，也不要发给 AI。

> 我是项目作者，这份推荐稿由 AI 助手协助整理，示例在 v1.2.31 上实际运行过。
