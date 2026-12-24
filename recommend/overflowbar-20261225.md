# 给 Mac 菜单栏加一排，收起来的图标照样能点：OverflowBar

## 📌 项目信息

- **项目名称**：EvanProgramming/OverflowBar
- **项目地址**：https://github.com/EvanProgramming/OverflowBar
- **项目简介**：把 Mac 菜单栏里不常点的图标挪到第二排。展开后点一下图标，打开的还是这个 App 原来的菜单。
- **项目图片**：https://raw.githubusercontent.com/EvanProgramming/OverflowBar/v1.6.3/docs/assets/second-row-redesign.png

## ✍️ 推荐理由

我是 OverflowBar 的开发者。

网盘平时在后台同步就行，没必要一直占着菜单栏。可一连上手机热点，又得赶紧找到它，点一下「暂停同步」。要是图标刚好被刘海挡住了，还得先切到一个菜单短一点的 App。

所以我给菜单栏加了第二排。平时收起来，要暂停同步就展开，点网盘图标，直接在它自己的菜单里暂停。图标放在哪一排，你自己选。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 中文官网 | [OverflowBar](https://overflowbar.top/zh/) |
| 在线文档 | [安装和权限说明](https://overflowbar.top/zh/install/) |
| 下载 | [GitHub Releases](https://github.com/EvanProgramming/OverflowBar/releases/latest) |

## 🖼️ 项目图片

![在布局编辑器里把邮件留在菜单栏，把音乐和快捷指令放到第二排](https://raw.githubusercontent.com/EvanProgramming/OverflowBar/v1.6.3/docs/assets/layout-preview.png)

## 操作示例

可以拿上图里的「快捷指令」试试。

1. 先确认菜单栏的「快捷指令」菜单里至少有一条可以运行的指令。
2. 打开 OverflowBar 的 **Menu Bar Layout**，在 **Shortcuts** 右边打勾，点 **Apply**。
3. 点菜单栏里的 OverflowBar，展开第二排。点「快捷指令」，就能从菜单里选刚才那条指令。

还有个不太好猜的操作。展开第二排以后，按左右方向键选图标，回车是左键，**Shift + 回车**是右键。

## 💡 使用前先留意

第一次打开可以先点欢迎窗口里的示例菜单栏，不用急着给权限。操作真正的菜单栏需要「辅助功能」。macOS 15 和 26 可以单独选图标，「屏幕录制」只在需要实时图标预览时才用得上。

macOS 27 上，同一个 App 的几个图标要一起挪。系统没提供菜单栏开关的项目暂时藏不了。自动调整开关后，OverflowBar 会关闭「系统设置」窗口，包括你原本就开着的窗口。

项目免费，按 GPL-3.0 开源。社区版用的是临时签名，未经过 Apple 公证。
