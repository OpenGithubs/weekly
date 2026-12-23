# WebGPU storm clouds

## 📌 项目信息

- **项目名称**：anriku-ventures/webgpu-storm-clouds
- **项目地址**：https://github.com/anriku-ventures/webgpu-storm-clouds
- **项目简介**：用 WebGPU 实时渲染积云、雷暴云和闪电，可以在浏览器里逐段查看 WGSL 源码。
- **项目图片**：[云层和闪电的截图（JPEG XL）](https://github.com/anriku-ventures/webgpu-storm-clouds/blob/main/clouds.jxl)

## ✍️ 推荐理由

我是 Anriku 的创始人。我们给自己的网站首页写了这个渲染器。如果你打开首页，看到的却是一幅静态的画，你的显卡可能已经画了七次闪电。

只测晴天的渲染速度，可能要等到第一次打雷，才发现访客的电脑跑不动。我们用同一片天空测两次，一次没有闪电，一次正好赶上闪电。每次先预热两帧，再计时五帧。只要有一次平均每帧超过 15 毫秒，首页就保留那幅画。

想看闪电是怎么分叉的，可以打开下面的着色器，在 `Jump to source` 里选 `cloud/lightning.wgsl`。即使浏览器不支持 WebGPU，也能读源码。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 使用说明 | [把云加到网页里](https://github.com/anriku-ventures/webgpu-storm-clouds#use-the-renderer) |
| 在线演示 | [对比有无闪电时的渲染耗时（含闪光）](https://anriku-ventures.github.io/webgpu-storm-clouds/) |
| 着色器 | [查看 storm-cloud.wgsl](https://anriku-ventures.github.io/webgpu-storm-clouds/?shader=storm-cloud) |
