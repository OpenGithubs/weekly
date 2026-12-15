# 开源项目推荐｜Signal Brief 信号早报

## 📌 项目信息

- **项目名称**　ChengTang1205/signal-brief
- **项目地址**　https://github.com/ChengTang1205/signal-brief
- **项目简介**　用 Python 把中英文 RSS 里的同一事件归到一起，保留每篇原文。读者可以直接对照各家报道，也能用 GitHub Actions 发布自己的早报。
- **开源协议**　MIT

## ✍️ 推荐理由

这里自荐一个从整理早报开始的项目。把几十个 RSS 源合到一起后，有两个很容易混淆的问题。14 家公司都发了 11 月营收公告，标题很像，却应该分开。七家媒体从股价、估值等角度写同一场并购谈判，标题差别很大，却值得放在一起读。

信号早报把这两组历史样本做成了可以切换的对照实验。点开「原始归档」看当时的分组，再切回「引擎回放」，看只用原始标题重跑的结果。引擎会检查公司名、月份和产品版本是否冲突。营收案例从一组拆成 14 组，并购案例仍保留为一组。

如果你在写爬虫、做 RSS 阅读器，或者每天都要整理新闻，可以单独下载这段 Python 代码，用自己的标题找出误合并和漏合并的情况。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线体验 | [对照同一事件的中英文报道](https://signal-brief-e8i.pages.dev/stories/?utm_source=opengithubs_weekly) |
| 实验样例 | [14 条月营收公告](https://signal-brief-e8i.pages.dev/lab/dedup/revenue/?utm_source=opengithubs_weekly) · [七种标题写同一场并购](https://signal-brief-e8i.pages.dev/lab/dedup/merger/?utm_source=opengithubs_weekly) |
| 复现与局限 | [去重审计与固定样本](https://github.com/ChengTang1205/signal-brief/blob/main/docs/audits/2026-12-dedup.md) |
| 自建说明 | [仓库文档](https://github.com/ChengTang1205/signal-brief#readme) |

## 🖼️ 项目图片

![14 条营收标题，原始归档 1 组，Python 回放 14 组](https://raw.githubusercontent.com/ChengTang1205/signal-brief/356ea398e856d7bff74a55d4af9c861659e971a0/brief_runner/lab/cards/revenue-zh.png)

## 💡 使用心得

读回放时建议展开原文。页面提供译文方便对照，引擎使用原始标题。如果两种语言对同一家公司用了完全不同的译名，仍可能漏掉关联。几组样本的结果也无法代表所有新闻的准确率。

## 接入或使用示例

打开营收案例，选择「下载引擎与样本」。在下载目录运行下面两条命令，Python 3.10 及以上即可，无需第三方包或 API 密钥。

```bash
python3 signal-brief-dedup.zip --example revenue
python3 signal-brief-dedup.zip --example merger
```

要试自己的数据，将标题按每行一条保存为 UTF-8 格式的 `headlines.txt`，再运行 `python3 signal-brief-dedup.zip --file headlines.txt`。整个回放在本地完成。
