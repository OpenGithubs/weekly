# 开源项目推荐｜Folkbench Switch

## 📌 项目信息

- **项目名称**：Folkbench/folkbench
- **项目地址**：https://github.com/Folkbench/folkbench
- **项目简介**：开源桌面客户端，用于保存多家 API 服务的连接配置，预览差异后写入 Claude Code、Codex、Gemini CLI 等编程工具。
- **项目图片**：https://raw.githubusercontent.com/Folkbench/folkbench/main/apps/switch/src/assets/brand/folkbench-icon-192.png

## ✍️ 推荐理由

Folkbench Switch 面向经常在官方接口和第三方 API 服务之间切换的开发者。它是基于 Tauri + Rust 的开源桌面客户端：把多家服务的 Base URL 和 API Key 存在本机，写入前先预览配置差异，再应用到 Claude Code、Codex、Gemini CLI、Aider、OpenCode、Kimi CLI 等工具各自的配置文件，并且只改连接相关字段，其他自定义设置会保留。

一个比较实用的细节是 Codex 凭据保护：切到第三方服务时会暂存官方登录凭据，切回时自动恢复。客户端还能按会话查看本机 Token 消耗，并按参考单价估算成本；可选开启本机脱敏，在请求发出前替换 API Key、邮箱、公网 IP 等敏感信息。本机功能不登录也能用。客户端代码以 Apache-2.0 开源，目前提供 macOS（Apple Silicon / Intel）和 Windows 的 Beta 安装包，最新版本是 0.1.0-beta.12。

同一仓库对应的网站 [folkbench.com](https://folkbench.com/?utm_source=github&utm_medium=awesome&utm_campaign=OpenGithubs-weekly) 还提供[中转站公开快照](https://folkbench.com/rankings?utm_source=github&utm_medium=awesome&utm_campaign=OpenGithubs-weekly)（可用率、首字延迟、价格）和[降智监控页](https://folkbench.com/arena?utm_source=github&utm_medium=awesome&utm_campaign=OpenGithubs-weekly)（身份探针一致率、Token、模型指纹）。排序沿用站内规则，包含合作档位与运营加分。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/Folkbench/folkbench#folkbench-switch |
| 官方博客 | https://folkbench.com/blog?utm_source=github&utm_medium=awesome&utm_campaign=OpenGithubs-weekly |
| 演示地址 | https://folkbench.com/switch?utm_source=github&utm_medium=awesome&utm_campaign=OpenGithubs-weekly |
| 相关讨论 | [V2EX：Folkbench Switch](https://www.v2ex.com/t/1249363) |

## 🖼️ 项目图片

![Folkbench Switch 客户端界面](https://raw.githubusercontent.com/Folkbench/folkbench/main/docs/images/readme-zh/switch.webp)

![使用流程：查看公开快照并在 Switch 中预览、应用本地配置](https://raw.githubusercontent.com/Folkbench/folkbench/main/docs/images/readme-zh/workflow.webp)

## 💡 使用心得

适合已经选好线路、希望少改各工具配置文件的场景。先在站内榜单看可用率、延迟和价格，再用 Switch 预览差异后写入本地配置。写入前建议确认只改了连接相关字段；切 Codex 官方与第三方服务时，可留意凭据是否按预期暂存和恢复。目前是 Beta，Windows 安装包尚未做 Authenticode 签名。

## 接入或使用示例

从 [Releases](https://github.com/Folkbench/folkbench/releases/tag/switch-v0.1.0-beta.12) 下载对应系统的安装包（最新为 0.1.0-beta.12）：

- macOS Apple Silicon：`Folkbench-Switch_0.1.0-beta.12_macos-arm64.dmg`
- macOS Intel：`Folkbench-Switch_0.1.0-beta.12_macos-x64.dmg`
- Windows x64：`Folkbench-Switch_0.1.0-beta.12_windows-x64.exe`

安装包与 SHA256 校验文件见同一发布页。安装后在客户端中保存服务的 Base URL 和 API Key，预览配置差异，再应用到目标工具。官方说明中的配置路径如下：

| 工具 | 配置文件 / 路径 |
|------|----------------|
| Claude Code | `~/.claude/settings.json` |
| Codex | `~/.codex/config.toml` |
| Gemini CLI | `~/.gemini/.env` 与 `settings.json` |
| Aider | `~/.aider.conf.yml` |
| OpenCode | `~/.config/opencode/` |
| Kimi CLI | `~/.kimi-code` / `~/.kimi` |

不要在 Issue、聊天或截图中粘贴 API Key 或包含凭据的配置。
