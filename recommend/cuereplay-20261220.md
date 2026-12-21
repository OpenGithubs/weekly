# CueReplay 听招｜刚才没看清的那一秒，能不能再看一眼？

## 📌 项目信息

- **项目名称**　CueReplay 听招
- **项目地址**　https://github.com/a842869143-source/cuereplay
- **项目简介**　Windows 上的复盘与朗读工具。从窗口最近 12 秒的采样或已有录像里挑出三帧，圈出错过的细节，听一句提示再试。
- **项目图片**　[Windows 版复盘板](https://raw.githubusercontent.com/a842869143-source/cuereplay/v0.1.0/docs/images/area-zh.png)

## ✍️ 推荐理由

我是听招的维护者。可以先试试[这段六秒飞行](https://a842869143-source.github.io/cuereplay/?lang=zh)。第一次让飞机直飞，最后一帧只告诉你没过。往前看一张，门环右边已经开始合上了。再飞一次，门环变黄时往左靠。

最初做这个工具时，有个很实际的问题。画面里爆了一团火，右上角也闪过一行字。按整幅画面的变化挑帧，常常只挑到那团火。听招允许你在任一帧上圈住右上角，重新计算那个小区域的变化。找错了还能点「换一个」，或直接拖时间条。

我们用合成画面把小提示放在 134 个不同的时间位置，旁边同时出现更大的闪光。按全画面挑帧有 13 次选中提示，事先圈对区域后有 134 次。换成同一位置轮流闪过六种状态，即使看完三组候选，也只有 34 次选中。[测试方法和失败样例](https://github.com/a842869143-source/cuereplay/blob/main/docs/validation.md#frame-selection)里保留了这组结果。这些数字只描述这两种合成场景。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线演示 | [六秒门环挑战，无需安装或账号](https://a842869143-source.github.io/cuereplay/?lang=zh) |
| 使用指南 | [导入录像、选取窗口和朗读快捷键](https://github.com/a842869143-source/cuereplay/blob/main/docs/guide.zh-CN.md) |
| 下载 | [Windows x64 免安装版与校验值](https://github.com/a842869143-source/cuereplay/releases/tag/v0.1.0) |

## 🖼️ 项目图片

![Windows 版听招。拖动时间条，用黄框圈住门环，再切换候选帧。](https://raw.githubusercontent.com/a842869143-source/cuereplay/0746438d56b7e4b09a1b315b6ef6b0d035fc6d47/docs/brand/replay-zh.gif)

## 💡 使用心得

有录像可以直接打开 MP4。想随时定格，需要先选定窗口并开始采样。黄框用来找变化，分享前要用黑框遮住隐私。导出的 PNG 默认只带问题，可以发给朋友，请对方只给一个提示。

复盘和本地朗读都能离线使用。如果想问 Skydive，需自行启动并提交问题，收到回答后可以手动粘贴朗读。真实会话的自动填框尚未验证。网页练习使用预写提示，动图来自程序界面和脚本指针。

项目采用 MIT 许可，首版程序未签名。作者自荐，开发、封面插画及文案使用了 AI 辅助。
