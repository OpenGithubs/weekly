# 用 luggage 找到写着 suitcases 的那一行

## 📌 项目信息

- **项目名称**：wll4188/almostgrep
- **项目地址**：https://github.com/wll4188/almostgrep
- **项目简介**：按意思逐行搜索英文文本，点开结果能看上下文。浏览器和命令行都能用。
- **项目图片**：https://raw.githubusercontent.com/wll4188/almostgrep/main/preview.png

## ✍️ 推荐理由

行李箱能放哪儿？在这份英文列车须知里按 Ctrl+F 搜 `luggage`，一处也找不到。第 6 行其实写得很清楚。

> Store large suitcases under the bottom bunk.

打开[列车示例](https://wll4188.github.io/almostgrep/#luggage)，在 **Literal** 和 **Meaning** 之间切换一下。前者按原词查，结果为空。后者把这句排在第一位。

这是我的开源项目。结果保留行号，点一下就能看原文。网页在当前标签页里给每一行算分，下载的 HTML 里连模型都带上了，断网也能搜。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 演示地址 | [换个词，试试找退票规定](https://wll4188.github.io/almostgrep/#refund) |
| 在线文档 | [中文说明](https://github.com/wll4188/almostgrep/blob/main/README.zh-CN.md) |
| 离线版 | [下载单文件 HTML，约 10.6 MB](https://github.com/wll4188/almostgrep/releases/latest/download/almostgrep.html) |

## 🖼️ 项目图片

![搜 luggage 时排在最前面的是放行李箱的说明](https://raw.githubusercontent.com/wll4188/almostgrep/main/preview.png)

## 💡 使用心得

还可以搜一下 `passport`。这份须知没提护照，语义搜索照样会给出几条结果。分数只表示相似度，得点回原文核对。语义模式主要适合英文，查中文原词可以用 **Literal**。

## 接入或使用示例

克隆仓库后，用 Node.js 18 或更新版本在仓库目录运行下面的命令，只看第一条结果和前后各两行。

```sh
node cli.js --limit 1 -C 2 luggage example.txt
```
