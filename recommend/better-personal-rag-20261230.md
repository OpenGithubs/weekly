# Better Personal RAG，给 AI 编程助手的随身知识库

## 📌 项目信息

- **项目名称**　ReachGa0/better-personal-rag
- **项目地址**　https://github.com/ReachGa0/better-personal-rag
- **项目简介**　项目自荐。把项目决定、修复代码和验证结果存成一份本地 Markdown 知识库，让编程助手按说话人和日期查到当时的依据。
- **项目图片**　https://reachga0.github.io/better-personal-rag/share-zh.jpg

## ✍️ 推荐理由

“上次导出 CSV，说要带 BOM 的是我，还是助手？”

在仓库的虚构示例里，1 月 1 日，助手建议在文件开头加上 UTF-8 字节序标记（BOM）。2 日，用户同意了。5 日，用户又说，给 API 客户端的那份不要加。

如果今天要重现 3 日导出的文件，该听哪一句？检索时可以指定日期、说话人和记录类型。这样，既能找到 3 日有效的决定，也能保留当初那条建议的出处。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 中文文档 | [安装、检索与迁移](https://github.com/ReachGa0/better-personal-rag/blob/main/README.zh-CN.md) |
| 交互演示 | [切换日期看当时的决定](https://reachga0.github.io/better-personal-rag/zh/#start) |
| 代码示例 | [保存修复代码并读回测试结果](https://github.com/ReachGa0/better-personal-rag/blob/main/examples/capture.py) |

## 🖼️ 项目图片

![Better Personal RAG 支持在本地离线检索 Markdown 项目笔记](https://reachga0.github.io/better-personal-rag/share-zh.jpg)

## 💡 使用心得

用 Python 3.11 或更高版本就能跑下面的示例，无需服务器或模型。换电脑时复制资料库目录即可。可选的语义索引需要另行安装并在新机器上重建。

它适合有选择地保留项目经验。已有笔记要明确选取片段入库，工具不会自动扫描整个笔记目录。资料库本身不加密。

## 接入或使用示例

下载源码并解压，在含 `bpr.py` 的目录里执行。第一行需要一个全新或空的演示目录。

```sh
python -I -B bpr.py --library ../bpr-demo init --demo
python -I -B bpr.py --library ../bpr-demo --brief recall --speaker user --as-of 2025-01-03
python -I -B bpr.py --library ../bpr-demo --brief recall --speaker user --kind decision
```

两次查询实测分别返回 `demo-v1` 和 `demo-v2`，都没有把助手最初的建议算到用户名下。
