# 文件搬完了，怎么知道少了哪一份？FolioTrail

## 📌 项目信息

- **项目名称**：FolioTrail
- **项目地址**：https://github.com/ayanamilmy/foliotrail
- **项目简介**：用 Rust 写的开源双栏文件管理器。Windows 版能按内容核对两个目录，找出换过名字、被覆盖或找不到的原件。
- **项目图片**：[核对样本](https://raw.githubusercontent.com/ayanamilmy/foliotrail/v2.0.0-alpha.5/docs/assets/Folder-check-ZH.gif)

## ✍️ 推荐理由

我是项目作者。做目录核对时，我给自己出了一道题。原目录有 1,000 个文件，备份也是 1,000 个，甚至精确到字节都一样大。现在可以清空旧盘了吗？

我在样本里动了点手脚。380 个文件改名或搬了家，10 个文件保留原名但改了内容，另有 10 个文件被相同大小的无关文件顶替了。只看路径，真正要处理的 20 个文件就淹没在一长串差异里了。

FolioTrail 先把能按内容找回的文件单独列出来。第一次试可以直接用浏览器跑仓库里的离线样本，看看那 10 个找不到的文件是哪些。Windows 桌面版还可以预览合并方案，把结果写进新目录。核对只能说明此次读取到的内容是否匹配，重要文件仍要另做独立备份。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 中文说明 | [功能和使用限制](https://github.com/ayanamilmy/foliotrail/blob/v2.0.0-alpha.5/README.zh-CN.md) |
| 离线演示 | [两组文件和本地核对页](https://github.com/ayanamilmy/foliotrail/releases/download/v2.0.0-alpha.5/FolioTrail-Demo.zip) |
| 视频介绍 | [Windows 文件历史](https://www.bilibili.com/video/BV1dYUizKESX/) · [剪贴板图片填入文件框](https://www.bilibili.com/video/BV1XGUHzWEie/) |
| 测试版 | [v2.0.0-alpha.5](https://github.com/ayanamilmy/foliotrail/releases/tag/v2.0.0-alpha.5) |

## 🖼️ 项目图片

![文件数量和总大小相同的两个文件夹，按内容核对后仍有 20 个原件需要检查](https://raw.githubusercontent.com/ayanamilmy/foliotrail/v2.0.0-alpha.5/docs/assets/Folder-check-ZH.gif)

## 接入或使用示例

解压离线演示，打开 `index.html`，选择 `old` 和 `backup` 重新计算。也可以在 Windows 发行包目录里用 PowerShell 运行以下命令，把两个路径替换为实际的样本目录。

```powershell
.\trail.exe compare "C:\Demo\old" "C:\Demo\backup"
```
