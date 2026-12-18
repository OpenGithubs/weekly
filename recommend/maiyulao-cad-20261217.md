# 脱离 AutoCAD 让 AI 直接读、画、改 DWG 图纸:Maiyulao CAD

## 📌 项目信息

- **项目名称**：daugf2527/maiyulao-cad
- **项目地址**：https://github.com/daugf2527/maiyulao-cad
- **项目简介**：纯 Rust 单文件 MCP 工具，免 AutoCAD、免 ODA，让 AI 直接读、画、改 DWG/DXF 图纸，算量、审图、出矢量 PDF。
- **项目图片**：https://www.zhihu.com/pin/2116471745997809290

## ✍️ 推荐理由

我是作者，项目 12 月 9 号开源，一周 225 星、真实安装包下载 1193 次。它不是装在 CAD 里面的插件，而是脱离 CAD 独立运行的自研 AI 工具：约 21MB 纯 Rust 单文件，内置 MCP server，Windows/macOS/Linux/Android 都能跑，全本地运行、图纸不上传。

解决的问题很具体：以前让 AI 看 DWG，要么装 AutoCAD 用 COM，要么装 ODA 转 DXF 再拼 Python，要么截图给视觉模型猜数字。这个工具直接解析 DWG/DXF，把文字、尺寸、图层、图块展开成结构化数据给 AI，面积、工程量都是几何算出来的，不是猜的。还能抓假尺寸、做两版图纸红线对比、导出矢量 PDF。

接上国产模型 DeepSeek 实测：一句话画出 180㎡三室一厅户型图；一句话把摩托车发动机拆成 6 张图纸，AI 还自己对照明细挑毛病出了修正版。视频见相关链接。

MIT 开源免费，已上官方 MCP Registry（io.github.daugf2527/maiyulao-cad）和 Glama。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/daugf2527/maiyulao-cad |
| 视频介绍 | https://www.zhihu.com/pin/2116471745997809290 |
| 相关讨论 | https://linux.do/t/topic/3370657 |
| 其他仓库 | https://glama.ai/mcp/servers/daugf2527/maiyulao-cad |

## 💡 使用心得

两步就能接：到 Releases 下载对应系统压缩包解压，把 `maiyulao-cad mcp` 配进 Claude Code / Cursor / Codex / WorkBuddy 等任意支持 MCP 的工具，然后直接跟 AI 说要画什么、算什么。工程、建筑、机电、机械每天收 DWG 的人最对口。
