# Apple Silicon 本地 45 秒复刻 Podwise：podcast-to-notion-skill

## 📌 项目信息

- **项目名称**：JinghaoZhao/podcast-to-notion-skill
- **项目地址**：https://github.com/JinghaoZhao/podcast-to-notion-skill
- **项目简介**：面向 Apple Silicon Mac 的本地优先播客转笔记 Agent Skill 兼 Python CLI，零外部 API Key / HF_TOKEN，约 45 秒本地完成 56 分钟播客说话人分离与转写，并通过 Notion MCP 自动同步 Podwise 风格中文/中英紫底双语结构化笔记。
- **项目图片**：https://raw.githubusercontent.com/JinghaoZhao/podcast-to-notion-skill/main/assets/social-preview.png

## ✍️ 推荐理由

日常收听 1–3 小时的小宇宙或英文科技/投研播客时，很多人喜欢 Podwise 同步到 Notion 的阅读体验（音频嵌入、目录、摘要、要点、Q&A、术语表、时间戳金句、2 层折叠脑图、分章节逐字稿及英文节目的紫底双语对照），但又不愿长期支付云端转录订阅费，或者不想折腾 OpenAI API Key 与 Pyannote 的 HuggingFace Token 申请。

`podcast-to-notion-skill`（MIT 开源）把整个声学处理链路彻底搬回 Apple Silicon 本地，并直接复用日常已经在使用的 AI 编程助手（Antigravity / Claude Code / Codex / Cursor / OpenCode）与官方 Notion MCP：

- **100% 本地声学管线，零外部语音 API**：音频归一化直接调用 macOS 原生 `/usr/bin/afconvert`（免强依赖 `ffmpeg`）；说话人分离采用 Senko（CoreML Pyannote VAD + CAM++，并内置纯 MLX Sortformer v2.1 自动回退），可有效过滤播客片头片尾 BGM；语音转写使用 `mlx-audio` 运行 `Qwen3-ASR-1.7B-8bit`，对中文、英文及中英夹杂表现稳定，在 M5 Pro 上实测 56 分钟节目约 45 秒完成（~75× 实时，`RTF = 0.013`）。
- **原生适配小宇宙与主流播客平台**：支持小宇宙（直接粘贴 App 分享文案即可自动提取链接、去除 `?s=` 追踪参数并解析 Shownotes 嘉宾与章节时间轴）、Apple Podcasts、RSS/Atom、Spotify（非独占）、YouTube（可选 `yt-dlp`）以及本地音频文件。
- **专为 Notion MCP 打磨的确定性渲染器**：纯 Python 标准库编写 `render_notion_md.py`，自动转义美元符号 `$`（防止被 Notion 误判为 KaTeX 公式）与 `<`（防止破坏 XML 标签），并按 `<= 9,000` 字符在章节/发言轮次边界切片，稳定顺序追加到 Notion 数据库；英文播客自动触发 `purple_bg` 紫底中英双语排版。
- **标准 `SKILL.md` + 独立离线 CLI**：既可通过 `npx skills add` 一键安装到主流 Agent，也能脱离 Agent 离线运行 Python CLI 输出本地 Markdown。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 中文文档 | https://github.com/JinghaoZhao/podcast-to-notion-skill/blob/main/README_CN.md |
| 英文文档 | https://github.com/JinghaoZhao/podcast-to-notion-skill/blob/main/README.md |
| 最新版本 (v0.1.1) | https://github.com/JinghaoZhao/podcast-to-notion-skill/releases/tag/v0.1.1 |
| Skill 规范定义 | https://github.com/JinghaoZhao/podcast-to-notion-skill/blob/main/SKILL.md |

## 🖼️ 项目图片

![Notion 紫底中英双语结构化输出效果](https://raw.githubusercontent.com/JinghaoZhao/podcast-to-notion-skill/main/assets/notion-preview.png)

![Apple Silicon M5 Pro 实测 56 分钟播客耗时拆解](https://raw.githubusercontent.com/JinghaoZhao/podcast-to-notion-skill/main/assets/benchmark.png)

## 💡 使用心得

适合持有 Apple Silicon Mac（M1–M5，建议 16GB+ 统一内存）、重度听小宇宙或英文长播客、并用 Notion 沉淀个人知识库的开发者。首次运行会自动下载约 2GB 开源模型权重（无需 HuggingFace Token）；若不连接 Notion MCP，也可以纯离线跑 CLI 获取说话人分离后的 Markdown 逐字稿。

## 接入或使用示例

```bash
# 一键安装为 Agent Skill（支持 Antigravity / Claude Code / Codex / Cursor / OpenCode）
npx skills add JinghaoZhao/podcast-to-notion-skill -g

# 初始化本地 Python 3.12 MLX 环境
uv venv .venv --python 3.12
uv pip install --python .venv/bin/python -e .

# 独立 CLI 离线运行（支持小宇宙 / Apple Podcasts / RSS / 本地音频）
.venv/bin/python -m podcast_pipeline.ingest "https://www.xiaoyuzhoufm.com/episode/..."
.venv/bin/python -m podcast_pipeline.transcribe "episodes/<episode_id>"
```
