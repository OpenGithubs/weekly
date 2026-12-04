# 项目短标题:Multigravity，用手机灵动岛远程审批和监控本地 AI 编程助手

## 📌 项目信息

- **项目名称**：GHSaiMo/antigravity-mobile
- **项目地址**：https://github.com/GHSaiMo/antigravity-mobile
- **项目简介**：面向 Google Antigravity 的开源原生移动伴侣，支持手机端零知识加密直连监控、灵动岛一键审批命令并追踪多智能体与配额。
- **项目图片**：https://raw.githubusercontent.com/GHSaiMo/antigravity-mobile/main/images/zh/hero.jpg

## ✍️ 推荐理由

平时在电脑上用 Google Antigravity 跑长时间重构、测试或 `/teamwork` 多智能体协作时，人离开工位去倒水、吃饭或通勤，任务很容易卡在一条高危命令授权或追问上干等。拿远程桌面在手机小屏上缩放操作既费劲又容易断连，Multigravity 就是为解决这个高频场景而写的全栈原生伴侣。

桌面端只需运行一个单文件 Go 网关 `mgy`（支持 macOS、Linux 和 Windows，可通过 Homebrew 或一键脚本安装）。网关走官方本地 ConnectRPC 协议直连电脑上正在运行的正版 Antigravity，不提取也不转发账号凭据；外网通信全程采用 `mgy-e2ee-v1`（P-256 ECDH + AES-GCM）端到端加密，中继节点只转发密文且无法解密内容，也允许自行部署中继。

客户端没有套网页壳，而是分别使用 SwiftUI（iOS、iPadOS 与 iPhone Duo 折叠屏）和 Jetpack Compose（Android）原生实现，同时附带 PC 网页工作台。在 iOS 上接入了原生 APNs 推送、主屏 4×4 配额与活跃对话小组件、锁屏实时活动以及灵动岛展开审批，不用解锁打开 App 就能直接批准或拒绝终端命令。对话内原生支持行内代码 Diff、LaTeX 公式、离线 Mermaid 架构图预览、Swarm 多智能体蜂巢拓扑以及 5 小时和每周配额的热力图统计。

项目采用 MIT 协议完全开源，免费无内购无广告，iOS 正式版已上架 App Store，Android 提供 Releases 直装 APK。客户端内置离线演示模式，下载后不需要先配置电脑网关也能打开体验完整界面。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://multigravity.app/zh.html |
| 下载地址 | https://github.com/GHSaiMo/antigravity-mobile/releases/latest |
| iOS App Store | https://apps.apple.com/app/id6835508934 |
| TestFlight 公测 | https://testflight.apple.com/join/YM7f4aSK |
| 演示视频 | https://github.com/user-attachments/assets/37360cde-3875-45bf-947e-7774e800094c |

## 🖼️ 项目图片

![Multigravity 界面总览](https://raw.githubusercontent.com/GHSaiMo/antigravity-mobile/main/images/zh/hero.jpg)

![灵动岛展开审批](https://raw.githubusercontent.com/GHSaiMo/antigravity-mobile/main/images/zh/screen_03_island_approval.jpg)

## 💡 使用心得

自己是项目维护者，日常会在出门前让桌面端跑一轮长任务，路上收到 APNs 推送后直接长按灵动岛看清命令摘要并放行，回来刚好验收 Diff。两点客观提醒，iOS App Store 目前面向海外 174 个地区上架，如果使用国区 Apple ID 可以通过 TestFlight 公测链接或 Releases 的 IPA 侧载安装；Android 端采用独立签名的 GitHub Releases APK 分发并支持应用内 SHA-256 校验更新，也兼容 Obtainium 订阅。想先看效果的话，打开 App 直接进离线演示模式即可，零配置。

## 接入或使用示例

```bash
# 1. macOS / Linux 安装本地网关（Windows 可用 PowerShell 一键脚本）
brew install GHSaiMo/tap/mgy

# 2. 启动网关并在终端生成专属加密子域名与一次性配对二维码
mgy

# 3. 手机端安装 Multigravity 扫码配对，或直接在浏览器打开终端给出的专属链接
```
