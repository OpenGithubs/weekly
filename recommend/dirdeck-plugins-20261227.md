# 给项目导出一份能跟着文件夹走的交付清单：DirDeck Plugins

## 📌 项目信息

- **项目名称**：fuxiaoai/dirdeck-plugins（作者自荐）
- **项目地址**：https://github.com/fuxiaoai/dirdeck-plugins
- **项目简介**：用 JavaScript 给 Mac 文件管理器写插件的开源 SDK，提供类型声明、8 个示例，以及能脱离宿主运行的校验和模拟测试工具。

## ✍️ 推荐理由

给同事发一个项目文件夹，附上文件列表，他拿到后却发现表里的路径全是我电脑上的。换成一棵目录树，能看清层级，可他还想用表格按文件大小筛选。

我把这几种需求放进了[目录结构与清单](https://github.com/fuxiaoai/dirdeck-plugins/tree/main/plugins/com.dirdeck.community.folder-tree)示例。同一份选区，可以预览目录树，也可以生成 Markdown 或 CSV 清单。想自己改，可以沿着 `main.js` 里的三个地方读：

1. `listCached` 读取选中的目录。勾选忽略隐藏项后，还会略过 `.git` 和 `node_modules` 等常见开发目录。
2. `manifestFormat` 控制表格格式。如果团队只收 CSV，可以从这里改默认值。
3. `writeStagedText` 把结果写进暂存区。读目录、预览文本、交付文件分开处理，改表格的列时不用重写整个界面。

SDK、工具脚本和示例采用 MIT 协议。可以独立读代码、跑模拟测试。要把插件装进文件管理器实机使用，需要 **DirDeck 官网版 2.5 预览**。宿主是商业软件，商店版 2.4 不提供自定义插件。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 开发文档 | [中文指南](https://github.com/fuxiaoai/dirdeck-plugins/blob/main/docs/PLUGIN_DEVELOPER_GUIDE_ZH.md) |
| API | [TypeScript 类型声明](https://github.com/fuxiaoai/dirdeck-plugins/blob/main/docs/dirdeck-plugin.d.ts) |
| 示例源码 | [目录遍历和清单导出](https://github.com/fuxiaoai/dirdeck-plugins/blob/main/plugins/com.dirdeck.community.folder-tree/main.js) |

## 🖼️ 项目图片

![目录树、交付清单和路径列表，来自插件仓库的功能示意图](https://raw.githubusercontent.com/fuxiaoai/dirdeck-plugins/dd4c2ebaecf732b279cc139c6381557f827ff7a8/plugins/com.dirdeck.community.folder-tree/preview.png)

## 接入或使用示例

在仓库根目录，用 Python 3 和 Node.js 就能试下面两条命令：

```sh
python3 scripts/pack_plugin.py --validate plugins/com.dirdeck.community.folder-tree
python3 scripts/pack_plugin.py --test plugins/com.dirdeck.community.folder-tree
```

我跑第二条时，返回的 `renderedPreviewKind` 是 `textPreview`，`actionId` 是 `save`，`actionOk` 为 `true`。这一步检查模拟宿主能否从预览走到保存。实际的文件授权、界面和导出结果还要在 Mac 上检查。
