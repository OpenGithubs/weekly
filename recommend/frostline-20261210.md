# 项目短标题:Frostline 桌面积雪

## 📌 项目信息

- **项目名称**：Yvsleyen00941/Frostline
- **项目地址**：https://github.com/Yvsleyen00941/Frostline
- **项目简介**：让雪落在 Windows 和 macOS 桌面上，积在每个打开的窗口顶部；每隔一会儿，一辆红色小铲雪车沿着窗口开过来，把雪推下去。免费开源（MIT）。
- **项目图片**：https://yorben.me/assets/og/frostline.jpg

## ✍️ 推荐理由

我是这个项目的作者，算是自荐。

桌面下雪的小工具不少，但大多只是让雪花从屏幕上飘过。Frostline 想做的是“真的积雪”：雪花落在每个真实窗口的上沿，慢慢堆成会从边上垂下来的雪堆。用鼠标可以把雪扫开，甩一下窗口也能把雪抖掉。每隔一段时间，一辆红色小铲雪车会沿着窗口开过来，把雪推到边上。还有一个“埋掉我的桌面”：20 秒暴风雪，然后铲雪车出动。

技术上是 Electron + WebGL2，画在一个透明、鼠标可以穿透的覆盖层上，所以下雪时照常工作。窗口位置通过 koffi 调用系统接口读取：只读取窗口在哪里，不读取窗口里的内容，不需要录屏或辅助功能权限，也从不联网。Windows 版待在通知区域，macOS 版在菜单栏。

适合十二月给桌面添一点节日气氛；如果你想做“透明覆盖层 + 跟踪窗口位置”这类桌面小工具，代码也可以参考。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 官网 | https://yorben.me/frostline/ |
| 中文使用说明 | https://yorben.me/guides/zhuomian-xiaxue/ |
| Microsoft Store | https://apps.microsoft.com/detail/9NZHKQNK4CG5 |
| 下载（GitHub Releases） | https://github.com/Yvsleyen00941/Frostline/releases/latest |

## 🖼️ 项目图片

![Frostline：窗口上的积雪和红色小铲雪车](https://yorben.me/assets/og/frostline.jpg)

## 💡 使用心得

- 支持 Windows 10/11（64 位）和 macOS 12 及以上（Apple 芯片和 Intel 都有安装包）。
- 雪量、风力和铲雪车多久来一次，都在一个小面板里调；随时可以清除或暂停下雪。
- 还附带八种冬季风格的文件夹图标，一键就能恢复原样。
- 安装包还没有代码签名：Windows 上如果 SmartScreen 拦截，点“更多信息 → 仍要运行”，或者直接用 Microsoft Store 版本；macOS 第一次打开需要在“系统设置 → 隐私与安全性”里点“仍要打开”。
