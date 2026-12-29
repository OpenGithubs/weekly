# 选完再决定复制、贴图还是录屏的 Windows 截图工具 · 轻框截图

## 📌 项目信息

- **项目名称**：ScalarCore/QingKuang
- **项目地址**：https://github.com/ScalarCore/QingKuang
- **项目简介**：轻框是用 Rust 写的 Windows x64 截图工具，选好一块屏幕就可以贴图、提取文字、滚动拼图，或者直接录成 MP4 和 GIF。
- **项目图片**：https://raw.githubusercontent.com/ScalarCore/QingKuang/main/docs/demo.webp

## ✍️ 推荐理由

项目维护者自荐。遇到只弹一次的报错，用鼠标框住那段字，按 T 钉在编辑器旁边。切到代码窗口，报错还在。要把错误码粘到搜索框里，框选后改按 O，就能对照原图复制。

0.1.4 的便携 ZIP 有 649,791 字节。程序借用了 Windows 的媒体编码和基础 OCR 能力。想提高识字效果还可以另下约 34 MB 的组件，图片在本机识别。翻译需要联网，会向所选服务发送识别文字。程序采用 MIT 许可，当前发布包未签名。

给想看实现的朋友留了个小实验。把同一张网页长图切成多张 736 像素高的画面再交给拼接器。每次下移 480 像素，五帧能够完全复原。步长增至 640，第二帧就对错了位置。项目里公开了成功和失败的用例，单独编译拼接模块就可以复现。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 源码和使用说明 | https://github.com/ScalarCore/QingKuang |
| 下载和校验 | https://github.com/ScalarCore/QingKuang/releases/latest |
| 长截图实验 | https://github.com/ScalarCore/QingKuang/blob/main/docs/scroll-demo.md |
| 中文实录 | https://www.bilibili.com/video/BV1SP2gzVEsX/ |
| 英文实录 | https://youtu.be/VihlXxjdUpk |

## 🖼️ 项目图片

![轻框截图选区操作](https://raw.githubusercontent.com/ScalarCore/QingKuang/main/docs/demo.webp)

## 💡 使用心得

默认按 Ctrl+Shift+A 开始。想截长网页时，尽量别把固定的聊天输入栏框进去，按 L 之后分几次往下滚，观察预览中的接缝，最后点对勾复制。
