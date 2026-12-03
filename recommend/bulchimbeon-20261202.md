# 只在代理工作时保持唤醒：Bulchimbeon

## 📌 项目信息

- **项目名称**：s3onghyun/bulchimbeon
- **项目地址**：https://github.com/s3onghyun/bulchimbeon
- **项目简介**：只在 AI 编程代理真正工作时阻止 Mac 休眠，代理空闲后恢复正常睡眠。
- **项目图片**：https://raw.githubusercontent.com/s3onghyun/bulchimbeon/main/docs/media/demo.gif

## ✍️ 推荐理由

Bulchimbeon（韩语「불침번」，守夜岗）是 macOS 菜单栏应用。Claude Code、Codex、Gemini CLI、Cursor Agent、Copilot CLI、Aider、OpenCode 等代理真正工作时，它阻止 Mac 休眠；仅仅开着的空闲会话不算工作。代理安静后自动交班，系统回到正常睡眠。

它从外部观察代理进程的 `caffeinate` 子进程和 CPU 使用率，不安装 hook，也不修改代理配置。macOS 版是单个应用：无守护进程，不安装 root 辅助程序，要求 macOS 13 及以上。

默认值班允许显示器休眠、系统保持唤醒。菜单中可以改成保持显示器常亮，或在管理员授权后合盖值班。合盖模式下，值班结束或应用退出（包括被强制退出）后，会在数秒内恢复原来的合盖休眠设置。温度过高时暂停值班，降温后恢复；使用电池且电量低于阈值（默认 20%）时撤岗。

当前版本 v0.12.8（2026-12-01 发布）。自 v0.12.6 起，macOS 应用使用 Developer ID 签名并经过 Apple 公证。许可证为 MIT。界面默认跟随系统语言，可以选简体中文。Linux 上另有 Go 命令行守护进程和托盘，使用同一套“是否正在工作”的判断。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 简体中文说明 | https://github.com/s3onghyun/bulchimbeon/blob/main/README.zh-CN.md |
| 最新发布 | https://github.com/s3onghyun/bulchimbeon/releases/tag/v0.12.8 |
| 讨论 | https://github.com/s3onghyun/bulchimbeon/discussions |
| 安全说明 | https://github.com/s3onghyun/bulchimbeon/blob/main/SECURITY.md |

## 🖼️ 项目图片

![代理工作时菜单栏小兵打开手电筒](https://raw.githubusercontent.com/s3onghyun/bulchimbeon/main/docs/media/demo.gif)

## 💡 使用心得

文档里的用法是替代一直开着的 `caffeinate` 或 `sudo pmset disablesleep 1`：防休眠只在代理干活时存在，空闲后释放。它不读取 AI 对话，也不保存进程命令行和环境变量。每天最多向 GitHub 查询一次新版本，请求里只有版本号，可以关闭。合盖值班每次开启需要管理员密码。

## 安装

Homebrew 6.0 及以上先信任 tap 一次，再安装：

```bash
brew trust s3onghyun/tap
brew install --cask s3onghyun/tap/bulchimbeon
```

也可以从 [v0.12.8 发布页](https://github.com/s3onghyun/bulchimbeon/releases/tag/v0.12.8) 下载 zip，核对 SHA-256 后放入 `/Applications`。

安装后确认菜单里已勾选 **🤖 代理值班（自动交班）**。没有反应时：

```bash
/Applications/Bulchimbeon.app/Contents/MacOS/Bulchimbeon --diagnose
```
