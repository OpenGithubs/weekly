# CineShot Studio：Windows 与浏览器端开源 Screen Studio 平替（纯本地 WebCodecs 60fps MP4/GIF）

## 📌 项目信息

- **项目名称**：ylty1516/cineshot-studio
- **项目地址**：https://github.com/ylty1516/cineshot-studio
- **项目简介**：面向 Windows、Linux 与浏览器的 MIT 开源 Screen Studio 替代方案。基于原生 WebCodecs（VideoEncoder + 48kHz AAC AudioEncoder）与 mp4-muxer 实现 100% 本地零上传录屏剪辑，支持阻尼弹簧自动缩放、OBS/系统录屏 MP4 一键本地「智能变焦」扫描、320 档时间轴音频波形与 16:9/1:1/4:3/9:16 社交画幅导出。
- **项目图片**：https://raw.githubusercontent.com/ylty1516/cineshot-studio/main/assets/cover-cineshot.png

## ✍️ 推荐理由

我是 CineShot Studio 的开发者（此前感谢收录 `piaohuitong-invoice-excel` #396）。很多 Windows 开发者和独立团队都喜欢 Screen Studio 那样带阻尼弹簧缩放、动态模糊和精致壁纸投影的产品演示视频，但 Screen Studio 仅限 macOS 且买断价格较高。

**CineShot Studio** 将整套渲染、音频同步与编码链路放进了浏览器原生硬件管线（零服务器上传、零外链 CDN、打开即用且内置中英双语切换）：

1. **真实阻尼弹簧相机物理**：提供 `迅捷` / `丝滑` / `电影` 三档弹簧预设与方向性动态模糊，支持点击舞台精准定位焦点与顶部一键「原画 / 成片对比卷帘」。
2. **OBS / 系统录屏 MP4 一键本地「智能变焦」（v1.2）**：哪怕是从 OBS Studio 或 Windows 截图工具录好的无点击埋点原始 `.mp4`，本地像素运动热区分析引擎（`engine/motion-analyzer.ts`）也能在 1 秒内扫描出操作热区并自动生成 2–5 段互不重叠的弹簧缩放块。
3. **320 档音频波形与 48kHz AAC 同步导出（v1.1）**：在非编时间轴中裁剪、删除静音停顿、调成 `0.5×–4×` 变速后，自动按片段重采样拼接音轨（含 6ms 余弦防爆音过渡），本地硬编输出标准 `+faststart` H.264 + 48kHz AAC `.mp4` 与清晰 GIF。

**开源说明**：TypeScript 渲染/音频/运动分析核心引擎与本地网页工作台均采用 MIT 许可证开源托管在 GitHub，在线免登录免费体验地址：[https://jungal.live/studio/?lang=zh](https://jungal.live/studio/?lang=zh)（免费版支持 720p 导出含右下角轻标识；另提供可选商业 Pro 买断版含 1080p/4K 零水印与独立 Windows 离线 `.exe`）。
