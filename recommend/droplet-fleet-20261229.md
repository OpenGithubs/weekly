# 水滴·五国舰阵

## 📌 项目信息

- **项目名称**：zzkws/droplet-fleet
- **项目地址**：https://github.com/zzkws/droplet-fleet
- **项目简介**：免费的中文 Three.js 浏览器游戏。驾驶一枚水滴穿过 300 艘战舰，打完可以换到对面一架截击机的视角，重看刚才那一局。
- **项目图片**：[17 号机跟拍截图](https://github.com/zzkws/droplet-fleet/blob/main/docs/replay-timing/figures/02-interceptor.jpg)

## ✍️ 推荐理由

这是项目方自荐。做回放时，我们想跟拍一架打中过水滴四次的战机。暂停一看，机尾写着 31，镜头跟的却是 17 号机。

31 是机型。要从全场 102 次命中里找出它的四炮，得按发射者编号查战役存档。前 300 个位置留给舰船，编号从 0 开始，17 号机的编号就是 `300 + 17 - 1 = 316`。按接触时间排好序，属于它的是第 **2、4、31、36** 发。它的第二发和第三发之间，另有 26 发炮弹碰到了水滴。

如果你也在做游戏回放，可以试试把选镜头拆成两步。先用事件表找出主角和时刻，再按这个时刻去取姿态、放相机。这样切换视角、慢放或跳过一段空镜，仍然能对齐同一发炮弹。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 免费试玩 | [电脑浏览器，使用键鼠](https://droplet-fleet.zzkws.chatgpt.site/) |
| 回放演示 | [停在第四次命中，切换机位](https://droplet-fleet.zzkws.chatgpt.site/replay-zh#hit-4) |
| 在线文档 | [带原图的开发手记](https://github.com/zzkws/droplet-fleet/blob/main/docs/replay-timing/README.md) · [事件表](https://github.com/zzkws/droplet-fleet/blob/main/docs/replay-timing/check/说明.md) |
| 视频介绍 | [B 站一分钟实机回放](https://www.bilibili.com/video/BV16J2MzsE6L/) |

## 使用示例

在项目源码根目录用 Node.js 22 或更高版本运行下列命令，可以从内置战役复核这四发和相邻战机的起降时间。无需开游戏或安装依赖。

```sh
node docs/replay-timing/check/verify.mjs .
```

游戏和回放含快速运动与闪光。开发和文稿整理使用了 AI 辅助。原创程序、构建和测试代码采用 MIT 许可，画面和第三方素材的使用范围见[来源与许可](https://github.com/zzkws/droplet-fleet/blob/main/来源与许可.md)。
