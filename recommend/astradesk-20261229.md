# 让 AI 在独立的 Windows 桌面操作应用 · AstraDesk

## 📌 项目信息

- **项目名称**：Moresyl/AstraDesk
- **项目地址**：https://github.com/Moresyl/AstraDesk
- **项目简介**：给 Codex、Claude Code 等 MCP 客户端一个单独的 Windows 桌面。AI 能操作里面的应用，你能在主桌面继续打字。
- **项目图片**：https://raw.githubusercontent.com/Moresyl/AstraDesk/main/docs/images/home.png

## ✍️ 推荐理由

用 AI 测试桌面应用时，一个常见问题是争抢焦点。AI 正在点击对话框，你切到编辑器输入文字，两边的操作就可能互相干扰。

AstraDesk 用 Windows 子会话运行被测应用，通过本机 stdio MCP 服务读取窗口和 UI Automation 控件，也能在需要时截图、点击或输入。你可以在查看器里接管键鼠，检查某一步，再把控制权交还给 AI。关闭查看器后，子桌面仍可在托盘运行。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 安装包 | [Windows x64 EXE 和 MSI](https://github.com/Moresyl/AstraDesk/releases/latest) |
| 在线文档 | [MCP 客户端接入与调用示例](https://github.com/Moresyl/AstraDesk/blob/main/docs/MCP.md) |
| 技术说明 | [桌面与会话架构](https://github.com/Moresyl/AstraDesk/blob/main/docs/ARCHITECTURE.md) |

## 🖼️ 项目图片

![在 AstraDesk 中选择只读或桌面操作权限并复制客户端配置](https://raw.githubusercontent.com/Moresyl/AstraDesk/main/docs/images/mcp-dark.png)

## 💡 使用心得

推荐在支持远程桌面主机和子会话的 Windows 11 专业版或企业版上使用。两个桌面共享账户和文件权限。先用只读模式确认连接，只给可信客户端开放输入权限。

## 接入或使用示例

安装并启动独立桌面，打开「MCP 接入」，选择「只读」，复制对应客户端的配置。重新加载客户端后，试着让它完成一次检查。

> 先调用 `astradesk_status`。如果 `desktopAvailable` 为真，再用 `astradesk_windows` 列出子桌面的窗口标题。不要截图或发送输入。
