# 项目短标题：直接改照片和 PDF 里的文字

## 📌 项目信息

- **项目名称**：vo1dfull/editanytext（作者自荐）
- **项目地址**：https://github.com/vo1dfull/editanytext
- **项目简介**：选中照片或 PDF 里的一个词，输入新的内容，字体、颜色和背景会自动对上。
- **项目图片**：https://raw.githubusercontent.com/vo1dfull/editanytext/main/src/ui/hero/sign-after.webp

## ✍️ 推荐理由

海报上错了一个字，原文件又找不到了，通常只能重做。EditAnyText 可以直接在图片上改。它先识别文字，再从 158 个字体家族里挑最接近的，擦掉旧字，补好背景，然后画上新字。

整个过程在浏览器里完成，文件不上传，不需要注册，也没有水印。识别用 PP-OCRv6，擦除用 LaMa，在本机显卡上通过 WebGPU 运行；没有合适的显卡时会换成更简单的方法。字体匹配部分用 Rust 编译成 WebAssembly。MIT 许可证。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线使用 | https://editanytext.in |

## 🖼️ 项目图片

![把路牌上的 MOTEL 改成 HOTEL](https://raw.githubusercontent.com/vo1dfull/editanytext/main/src/ui/hero/sign-after.webp)

## 💡 使用心得

印刷体的拉丁字母效果最好。手写字、弯曲的文字和强反光的照片目前还不理想。
