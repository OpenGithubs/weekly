# 在 Zotero 里看懂一篇论文：HypePaper for Zotero

## 📌 项目信息

- **项目名称**：ca1773130n/hypepaper-zotero
- **项目地址**：https://github.com/ca1773130n/hypepaper-zotero
- **项目简介**：在 Zotero 里点一下 arXiv 论文，右侧就能看到它做了什么、代码在哪里。
- **项目图片**：https://raw.githubusercontent.com/ca1773130n/hypepaper-zotero/main/docs/screenshot.png

## ✍️ 推荐理由

文献库里的论文越存越多，标题看着眼熟，却想不起讲了什么。装上这个插件后，选中一篇 arXiv 论文，右侧面板会显示一段简短摘要。比如选中 LoRA 那篇，会看到：

> 该论文旨在解决将大型预训练语言模型适配到多个下游任务时，全面微调效率低下的问题。

下面是代码仓库链接，以及 HypePaper 网站上完整分析的链接，不用再去搜索引擎里找。

点「开启」之前，插件不发送任何内容。开启后只发送所选论文的 arXiv 编号和界面语言，不会发送标题、笔记和文件。

我是项目作者。插件免费，MIT 开源，看摘要和链接不用注册。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 中文说明 | [README 中文部分](https://github.com/ca1773130n/hypepaper-zotero#中文说明) |
| 下载 | [最新发布页](https://github.com/ca1773130n/hypepaper-zotero/releases/latest) |
| 论文网站 | [HypePaper 中文版](https://hypepaper.app/zh-Hans?utm_source=opengithubs-weekly&utm_medium=community&utm_campaign=opengithubs-2612) |

## 🖼️ 项目图片

![Zotero 右侧面板里的 HypePaper 栏目（英文界面）](https://raw.githubusercontent.com/ca1773130n/hypepaper-zotero/main/docs/screenshot.png)

## 💡 使用前要知道的

- 只支持有 arXiv 编号的论文，其他条目不会显示这一栏。
- 分析已有中文翻译的论文显示中文摘要，其余显示英文。
- 1.0.2 版在 macOS 版 Zotero 11.0 上测试过，1.0.0 版在 Zotero 7.0.15 上测试过。Windows 和 Linux 还没试过。
- 在网站上看完整分析需要注册免费账号。网站另有付费版，用这个插件不需要付费。

## 安装

1. 从[最新发布页](https://github.com/ca1773130n/hypepaper-zotero/releases/latest)下载 `.xpi` 文件。
2. 在 Zotero 中打开「工具 → 插件」，点击齿轮图标，选择从文件安装插件。
3. 选中一篇 arXiv 论文，在 HypePaper 栏目中点击「开启」。
