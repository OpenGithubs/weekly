# ChatBranchKit，单独保存 ChatGPT 或 Claude 的一条对话分支

## 📌 项目信息

- **项目名称**：feiguang50-hub/chatbranchkit
- **项目地址**：https://github.com/feiguang50-hub/chatbranchkit
- **项目简介**：在浏览器里打开聊天记录导出包，选一条分支，去掉不想分享的消息，存成离线网页或 Markdown。

## ✍️ 推荐理由

整理一段问答时，修改过的提问很容易被当成连续的追问。比如问完“怎么查 app.js 的提交记录”，又把第二句分别改成“只看最近三次提交”和“也要改名前的记录”。两版回答各有用处，写进同一份笔记就容易看错命令。

我做了 ChatBranchKit，可以沿着导出文件里消息之间的引用关系，把共同的开头和选中的那一版拼在一起。ChatGPT 用的是 `mapping` 里的父节点，Claude 用的是 `parent_message_uuid`。如果原文件只有按时间排列的消息，就按原顺序显示。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线试用 | [Git 文件历史示例](https://feiguang50-hub.github.io/chatbranchkit/) |
| 隐藏邮箱 | [分享照片示例](https://feiguang50-hub.github.io/chatbranchkit/#photos) |
| 使用说明 | [支持的导出格式和大小限制](https://github.com/feiguang50-hub/chatbranchkit/blob/main/README.zh-CN.md) |
| 离线版 | [下载单个 HTML 文件](https://github.com/feiguang50-hub/chatbranchkit/releases/latest/download/ChatBranchKit.html) |

## 🖼️ 项目图片

![同一个问题有三种追问，右侧只显示选中的那一版](https://raw.githubusercontent.com/feiguang50-hub/chatbranchkit/main/docs/preview-zh.png)

## 使用示例

打开网页，选“也要改名前的记录”，预览里会出现 `git log --follow -- app.js`。换成“只看最近三次提交”，命令就变成了 `git log -3 -- app.js`。点“编辑示例”还能去掉单条消息，看看导出的文件里剩下哪些内容。

用自己的记录时，先从 ChatGPT 或 Claude 导出 ZIP。文件在浏览器里处理，也可以下载离线版，断网后再打开。当前只保留用户和助手的文字，图片和附件会跳过。分享前请再看一遍预览，特别是回答里引用的人名和邮箱。
