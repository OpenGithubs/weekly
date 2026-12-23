# 滚动字幕转文稿，哪些重复行该留？Caption Pace

## 📌 项目信息

- **项目名称**：jsksjosk199-lang/caption-pace
- **项目地址**：https://github.com/jsksjosk199-lang/caption-pace
- **项目简介**：在浏览器本地批量整理 SRT 和 WebVTT 字幕，导出文稿和带时间码的副本。单独打开一份，还能逐行恢复、查重叠和读速。
- **项目图片**：https://raw.githubusercontent.com/jsksjosk199-lang/caption-pace/3ab87bd3b6d1efb53c011e9fcff223a2f30c1574/docs/batch-preview-zh.png

## ✍️ 推荐理由

一段访谈里，嘉宾说了两次“等等！”，两句都得留。另一种重复来自滚动显示，上一句还在屏幕上，下一句已经接进来了。把每一屏文字直接拼起来，同一句就会多抄一遍。

这是我们维护的 MIT 开源工具，开发和这篇介绍有 Codex 协助。工具只对照相邻字幕的整行，保留独立的两句“等等！”。它不能从文字判断真实语气，所以单份处理会列出每个建议删除的位置，允许手动恢复。

## 🔗 相关链接

| 类型 | 链接 |
|---|---|
| 演示地址 | [两份自编字幕，打开即可试](https://jsksjosk199-lang.github.io/caption-pace/zh/youtube-subtitle-cleaner/?example=batch) |
| 在线文档 | [去重规则和导出限制](https://github.com/jsksjosk199-lang/caption-pace/blob/cleaner-v0.3.0/docs/rolling-captions.md) |
| 离线使用 | [带中文界面的单文件 HTML 预览版](https://github.com/jsksjosk199-lang/caption-pace/releases/tag/cleaner-v0.3.0) |

## 🖼️ 项目图片

![上面的滚动字幕从六行变成三行，下面独立说出的两句“等等！”都保留](https://raw.githubusercontent.com/jsksjosk199-lang/caption-pace/3ab87bd3b6d1efb53c011e9fcff223a2f30c1574/docs/batch-preview-zh.png)

## 💡 使用心得

点开示例，先展开两份文稿，再下载 ZIP。第一份由 6 行整理成 3 行，第二份保留两句“等等！”。解压会得到两份 TXT、两份 SRT 和两份 VTT。

一批最多 20 份 UTF-8 字幕，单份最大 5 MiB，合计不超过 10 MiB。批量模式会应用全部建议。导出的字幕省略了原样式、位置和逐词时间，建议保留原件。

## 接入或使用示例

在[单份示例](https://jsksjosk199-lang.github.io/caption-pace/zh/youtube-subtitle-cleaner/)里展开「检查时间轴和读速」，再恢复 00:00:04.000 对应的「等云散开。」。这条字幕只停留了 10 毫秒，页面会列出两项提醒。点时间码可以回到原文核对。
