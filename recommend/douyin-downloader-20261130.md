# 抖音 Agent Skill 与命令行：douyin-downloader

## 📌 项目信息

- **项目名称**：jiji262/douyin-downloader
- **项目地址**：https://github.com/jiji262/douyin-downloader
- **项目简介**：面向 AI Agent 的抖音 Skill 和命令行：让 Claude Code、Codex 等查热榜、搜索、看博主资料、录直播、转写媒体，每条命令只输出一行 JSON；不接 Agent 时也能按配置批量下载视频和图集。
- **项目图片**：https://socialify.git.ci/jiji262/douyin-downloader/image?custom_description=AI+agent+skill+and+CLI+for+Douyin%3A+hot+board%2C+search%2C+live+recording%2C+transcription.&description=1&font=Source+Code+Pro&forks=1&owner=1&pattern=Circuit+Board&stargazers=1&theme=Light

## ✍️ 推荐理由

douyin-downloader 把命令行输出当成给 Agent 的接口来设计：`douyin-dl agent` 的每个子命令只往标准输出写一行 JSON，带 schema 版本号，错误码和退出码固定，[契约文档](https://github.com/jiji262/douyin-downloader/blob/main/skills/douyin-dl/references/contract.md)逐字段写明。Agent 读这一行就能判断是成功、失败还是需要先登录。Playwright、Whisper、FFmpeg 都是可选依赖，`douyin-dl agent doctor` 会列出缺少的组件和对应的安装命令。

不接 Agent 时，它是一个按 YAML 配置运行的批量下载工具：支持单个作品、博主主页、合集、音乐、点赞和收藏，用 SQLite 去重，增量模式会跳过磁盘上已有的文件。11 月底的更新里，命令行直连改用纯 Python 签名请求接口，单视频、合集、音乐、点赞和收藏链接重新能取到数据，日常作品也加了 App 详情接口兜底（目前在 main 分支）。

项目采用 MIT 协议，仓库约 1.27 万 star。使用时请遵守版权、隐私和平台规则。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/jiji262/douyin-downloader#readme |
| 相关讨论 | https://linux.do/t/topic/2515409 |
| 相关仓库 | [Skill 目录](https://github.com/jiji262/douyin-downloader/tree/main/skills/douyin-dl) |

## 🖼️ 项目图片

![douyin-downloader](https://socialify.git.ci/jiji262/douyin-downloader/image?custom_description=AI+agent+skill+and+CLI+for+Douyin%3A+hot+board%2C+search%2C+live+recording%2C+transcription.&description=1&font=Source+Code+Pro&forks=1&owner=1&pattern=Circuit+Board&stargazers=1&theme=Light)

## 💡 使用心得

先运行 `douyin-dl agent doctor` 看缺哪些组件，再按需要安装：登录和搜索要 Playwright，转写要 Whisper，直播录制要 FFmpeg。只想让 Agent 查数据时用 Skill；要批量保存视频和图集时直接用命令行，在 `config.yml` 里设好链接、保存路径和数量。

## 快速开始

需要 Python 3.10+。

```bash
uv tool install douyin-dl-cli    # 或：pipx install douyin-dl-cli
douyin-dl agent doctor
douyin-dl agent hot --max 3
```

在 Cursor、OpenCode 等 Agent 里安装 Skill：

```bash
npx skills add jiji262/douyin-downloader
```

按配置批量下载：

```bash
douyin-dl -c config.yml -u "https://www.douyin.com/user/..."
```
