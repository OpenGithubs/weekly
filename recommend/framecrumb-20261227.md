# 开关亮了一下又灭了，怎么把这一瞬间写进 Issue？Framecrumb

## 📌 项目信息

- **项目名称**　Framecrumb
- **项目地址**　https://github.com/mokeleke/framecrumb
- **项目简介**　把录屏中的短暂故障整理成带时间戳的对照图和复现说明，也能用截图或 Playwright trace 制作可点击的离线教程。
- **项目图片**　[从录屏到可点击教程的编辑过程](https://raw.githubusercontent.com/mokeleke/framecrumb/v1.4.0/docs/assets/walkthrough.gif)

## ✍️ 推荐理由

点一下「每周摘要」，开关亮了，又自己关了。点击前后各截一张图，开发者收到的可能是两张几乎一样的图。直接发整段桌面录屏，还得担心通知、姓名和其他窗口一起出现在公开 Issue 里。

用 Framecrumb 打开录屏，在出问题的时间附近提取画面。挑出「关、开、关」三帧，工具会在同一位置放大有变化的小区域。补上复现步骤、预期结果和实际结果后，可以把 PNG 和文字直接放进 Issue。每帧都标有取样时间，方便回到原片核对。

输入文件在浏览器本地处理，无需登录或配置 API Key。下载单个 HTML 文件后可以断网使用，源码采用 MIT 许可证。

这是项目维护者自荐。Codex 参与了开发、测试和本次投稿。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 原片和输出 | [先看开关闪回，再对照下方三帧](https://mokeleke.github.io/framecrumb/bug-report/zh.html) |
| 在线试用 | [用示例提取画面](https://mokeleke.github.io/framecrumb/?lang=zh&demo=moment) |
| 制作教程 | [把十秒录屏做成五步操作指南](https://mokeleke.github.io/framecrumb/learn/zh.html) |
| 使用说明 | [中文 README](https://github.com/mokeleke/framecrumb/blob/v1.4.0/README.zh-CN.md) |

## 🖼️ 项目图片

![同一次点击，第一排是取样时间与画面，第二排放大第一个开关从关到开再到关的过程](https://mokeleke.github.io/framecrumb/bug-report/frames.zh.png)

## 💡 使用心得

演示来自专门写的测试界面。开关设置了 180 毫秒的回退定时器。普通教程倾向于保留稳定画面，恰好容易漏掉中间的「开」。图中标注的是视频取样时刻，不能据此推断代码实际运行了多少毫秒。分享自己的录屏时，最好先逐帧检查个人信息，尤其要留意会移动的字段。

## 接入或使用示例

打开上方在线示例，点「提取变化画面」。取消中间一帧，看看剩下的两帧能否说明问题，再选回去。点「保存 ZIP」，解压后可以查看 `frames.png` 和 `report.md`。
