# TabRetake｜网页改版后，用同一份操作步骤重拍 README 动图

## 📌 项目信息

- **项目名称**：gnawbit/tabretake
- **项目地址**：https://github.com/gnawbit/tabretake
- **项目简介**：把网页操作保存为可编辑的 JSON 步骤，改版后在新页面上重跑，在本地生成 README 动图和竖屏视频。

## ✍️ 推荐理由

我是 TabRetake 的维护者。给 Web 项目发新版时，按钮换了位置，文档里的旧动图就容易让人点错。TabRetake 把演示步骤保存在文件里，可以和代码一起维护。下次发版时，命令行或编程助手可以用这些步骤重新操作浏览器，录下新版界面。

以 2048 为例，旧版的「New Game」在说明文字下方，新版挪到了右边。两版按钮都保留了 `.restart-button` 这个 CSS 类名，同一份步骤就能找到它。点击后，脚本还会检查棋盘上是否只剩两块数字、分数是否归零。这样可以在录制时发现操作没有生效的问题。

## 🖼️ 项目图片

![同一份步骤在两个版本的 2048 中找到移动后的按钮并重新开局](https://raw.githubusercontent.com/gnawbit/tabretake/main/docs/examples/2048/comparison.gif)

## 💡 使用心得

录制前先准备好可重置的演示数据。重拍会再次执行页面操作。如果按钮名称或选择器也改了，要先更新对应步骤。只想调整字幕、画面缩放或 GIF 体积时，可以复用上次的录像和时间线。

## 接入或使用示例

准备 Node.js 22 或 24 和 Chrome 或 Edge，在空目录里试跑自带的演示。

```bash
npm install --global --include=optional @gnawbit/tabretake@0.8.1
tabretake demo --preset daylight
```

打开 `demo/demo.gif` 和 `demo/demo-9x16.mp4` 查看横版动图和竖屏视频。成片为无声视频，项目采用 MIT 许可。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | [中文使用指南](https://github.com/gnawbit/tabretake/blob/v0.8.1/docs/guide.zh-CN.md) |
| 演示地址 | [在两个版本的 2048 上重拍](https://gnawbit.github.io/tabretake/retake-readme-gif/) |
| 竖屏样片 | [用 Ray.so 制作日出图标](https://gnawbit.github.io/tabretake/daybreak/) |
