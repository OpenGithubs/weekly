# 项目短标题:android-phone-bridge

## 📌 项目信息

- **项目名称**：hsd221/android-phone-bridge
- **项目地址**：https://github.com/hsd221/android-phone-bridge
- **项目简介**：自托管、免 Root 的 Android 11+ MCP 桥接工具，手机经蜂窝/Wi-Fi 主动出站直连，支持 21 项工具、低 Token 控件树与分应用读写控权。
- **项目图片**：https://raw.githubusercontent.com/hsd221/android-phone-bridge/main/docs/assets/demo-workflow.gif

## ✍️ 推荐理由

常见手机自动化 MCP 方案大多依赖 USB/局域网 ADB 或每步传高分辨率截图：外出 4G/5G 无法直连，Token 消耗大，且打开调试即交出整机权限。

Android Phone Bridge 采用出站 WSS 架构 + Kotlin 原生客户端（Android 11+）+ Node.js 22+ Bridge，带来几个实用设计：

- **免 Root、流量可用**：手机主动出站连接自托管 Bridge，无需公网端口或穿透，可搭配本地私有大模型。
- **低 Token 交互**：无障碍控件树 + `compact` 精简返回 + `phone_batch`（1–8 步批量编排），按需才截图。
- **权限边界清晰**：默认全拒绝，支持白/黑名单/YOLO 三种应用权限模式、读写分离、密码界面拦截与通知栏随时暂停；Keystore 加密存储凭证，服务端不落盘屏幕与输入内容。
- **可选 Shizuku 增强**：非 Root Shizuku 增强应用启动、本地解锁、按键输入及后台剪贴板读取，不开放通用 Shell。

项目采用 Apache-2.0 开源，提供中英双语文档、`v0.4.0` 跨平台单文件、APK 及多架构 GHCR Docker 镜像。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/hsd221/android-phone-bridge/blob/main/README.zh-CN.md |
| 发行版本 | https://github.com/hsd221/android-phone-bridge/releases/tag/v0.4.0 |
| 协议规范 | https://github.com/hsd221/android-phone-bridge/blob/main/docs/PROTOCOL.md |

## 🖼️ 项目图片

![AI Agent 通过 MCP 操作 Android 手机演示](https://raw.githubusercontent.com/hsd221/android-phone-bridge/main/docs/assets/demo-workflow.gif)

![终端二维码配对](https://raw.githubusercontent.com/hsd221/android-phone-bridge/main/docs/assets/pair-terminal-qr.png)

## 💡 使用心得

初次体验可用单文件程序配 `--allow-insecure-lan` 在局域网内扫码试跑，只放行计算器等单个应用即可验证完整链路。Android 13+ 侧载安装后需在“应用信息 → 允许受限制的设置”中解锁无障碍开关。

## 接入或使用示例

```json
{
  "mcpServers": {
    "phone": {
      "url": "https://phone-bridge.example.com/mcp",
      "headers": {
        "Authorization": "Bearer <harnessToken>"
      }
    }
  }
}
```
