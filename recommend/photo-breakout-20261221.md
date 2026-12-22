# 浏览器本地人像抠像与破框网格照片编辑器：Photo Breakout

## 📌 项目信息

- **项目名称**：holynova/photo-breakout
- **项目地址**：https://github.com/holynova/photo-breakout
- **项目简介**：零框架、纯浏览器本地运行的开源照片编辑器（MIT），利用 Google MediaPipe 自动识别人像并置顶于白色网格前方，做出“人物跃出网格”的立体效果并导出高清 PNG。
- **项目图片**：https://raw.githubusercontent.com/holynova/photo-breakout/main/assets/readme/screenshot-desktop.png

## ✍️ 推荐理由

很多人发朋友圈或摄影作品时喜欢制作“人物冲破白色分隔线”的立体破框效果，但常规做法需要在桌面修图软件里手动抠图、分图层与反复擦除边缘。**破框（Photo Breakout）**把这个流程做成了打开浏览器即可使用的轻量工作台。

项目完全基于原生 HTML/CSS/JavaScript 构建，没有任何前端框架依赖。打开网页即可先用内置的雪山示例照片试玩，或按三步教程导入单张/多张自己的人像照片。人像识别采用 Google MediaPipe SelfieMulticlass（256×256 float32，Apache-2.0）在浏览器本地完成 CPU 推理（工作图最长边限制为 512 px），照片与蒙版全程不上传服务器，兼顾效果与隐私安全。同时，约 16 MB 的模型与运行库仅在用户首次导入自选照片时才按需加载并走浏览器缓存，不拖慢首屏加载速度。

对于自动抠像不够贴合的局部发丝或衣物边缘，工作台内置了画笔涂抹与键盘修整功能；网格参数也支持横格/竖格独立增减（默认 3×3）、线宽调节（0.3–4）与外框内缩调节（1–18），调整完成后可导出长边最高 1800 px 的 PNG 成品。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线体验 | https://xiaosang.cc/photo-breakout/ |
| 视频介绍 | https://github.com/holynova/photo-breakout/releases/tag/v1.6.2 |
| 问题反馈 | https://github.com/holynova/photo-breakout/issues |

## 🖼️ 项目预览

![破框 Photo Breakout 桌面工作台](https://raw.githubusercontent.com/holynova/photo-breakout/main/assets/readme/screenshot-desktop.png)

![三步制作破框图](https://raw.githubusercontent.com/holynova/photo-breakout/main/assets/readme/guide-steps.webp)

<p align="center">
  <img src="https://raw.githubusercontent.com/holynova/photo-breakout/main/assets/readme/screenshot-mobile.png" alt="手机工作台" width="280">
</p>

## 💡 使用与本地运行

1. **直接在线试用**：访问 [https://xiaosang.cc/photo-breakout/](https://xiaosang.cc/photo-breakout/)，可直接点击内置示例照片调整横竖格数、线宽与外框内缩，或点击导入本地照片生成自己的破框图。
2. **本地部署开发**：

```bash
git clone https://github.com/holynova/photo-breakout.git
cd photo-breakout
npm ci
npm run dev
```

检查构建：`npm run check`（语法检查 + 构建）。
