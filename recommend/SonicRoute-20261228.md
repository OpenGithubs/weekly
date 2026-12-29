## SonicRoute 按应用分配 Windows 音频输出

## 📌 项目信息

- **项目名称** kunkunkunQoQ/SonicRoute
- **项目地址**　https://github.com/kunkunkunQoQ/SonicRoute
- **项目简介** 免费开源的 Windows 按应用音频路由工具：把每个应用的声音同时送到不同的输出设备，v2.20 新增原生插件系统与 9 触发器 / 42 动作的自动化。
- **项目图片**　![SonicRoute 路由画布](https://raw.githubusercontent.com/kunkunkunQoQ/SonicRoute/master/docs/images/routing-canvas-v2.00-preview.png)

## ✍️ 推荐理由

Windows 自带的音量混合器只能调音量，不能让不同应用走不同设备。SonicRoute 解决的就是这个问题：游戏走音箱、Discord 走耳机、音乐走蓝牙，可以同时进行，还能在路由画布上拖拽分配。

v2.20（2026-12-25 发布）新增了原生插件系统（Full / Lite 均可用），自动化扩展到 9 种触发器、42 个动作，比如应用启动、设备插拔时自动切换路由；另有音频分组与音量联动、多输出同步窗口，以及两台电脑互传音频的 Windows Link。项目 GPL-3.0 开源，.NET 10 Native AOT 单文件，便携免安装。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 版本下载 | [Releases](https://github.com/kunkunkunQoQ/SonicRoute/releases) |
| 相关讨论 | [小众软件介绍帖](https://meta.appinn.net/t/topic/95524) |
| 技术文章 | [How Windows Per-App Audio Routing Actually Works](https://dev.to/_e5b4c13742d531c77f49b/how-windows-per-app-audio-routing-actually-works-and-the-tool-i-built-around-it-d2l) |

## 🖼️ 项目图片

![SonicRoute 路由画布](https://raw.githubusercontent.com/kunkunkunQoQ/SonicRoute/master/docs/images/routing-canvas-v2.00-preview.png)

## 接入或使用示例

下载 Releases 里的便携版，解压后运行，在路由画布上把应用拖到目标输出设备即可；也可以在自动化编辑器里配置触发器与动作，让路由随应用启动、设备插拔自动切换。
