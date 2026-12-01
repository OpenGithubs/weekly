# 本地 AI 短视频与口播工作台：帧舟 FrameSkiff

## 📌 项目信息

- **项目名称**：hafung/LocalVideoFactory
- **项目地址**：https://github.com/hafung/LocalVideoFactory
- **项目简介**：全本地运行的开源 AI 短视频工作台，支持文案自动配音、字幕对齐、配画面成片，以及真人口播精剪，普通 CPU 即可使用。
- **项目图片**：https://raw.githubusercontent.com/hafung/LocalVideoFactory/main/docs/screenshots/studio.png

## ✍️ 推荐理由

做短视频的时候，写完文案往往只是开始，后面还要在配音工具、剪辑软件、字幕打轴、素材站、版权音乐库之间来回切换，稍微改几句稿子就得重走一遍流程。**帧舟（FrameSkiff）** 把这些环节收进了一个跑在本机的开源桌面工作台里，覆盖两种最常用的创作场景：

1. **文案成片**：输入一段文案（原片可选），自动拆分成镜，本机用 Qwen3-TTS 生成旁白并用 SenseVoice 按真实语音对齐字词级时间轴，再结合原片多模态智能选段、本地素材库（支持 Qwen3 Embedding 语义检索）或免费在线素材（Pexels / Pixabay / Coverr / Wikimedia Commons）补画面，叠加 Openverse 默认 CC0 的免费配乐和旁白闪避三路混音，生成实时预览并导出 MP4 / MP3 / SRT / ASS。生成后可以直接在分镜卡片里换画面、合并多句共用镜头，或用 `|` 手动调整高亮短语，改字幕无需重新配音。
2. **口播精剪**：导入真人口播录像，保留本人原声，自动缩短长停顿并支持口头语删减试听，给重点内容补提示卡、图解、B-roll 或画中画，也支持提取精彩片段并一键导出包含 MP4、封面帧和发布文案的发布包。

项目采用 MIT 协议开源，核心推理均在本机 CPU 即可运行，无需独立显卡或云端按量付费订阅。最新发布的 `v0.2.13` 针对国内网络和轻配置设备做了重点打磨：支持下载前自选非系统盘目录、后台一键跨盘迁移、HF-Mirror 和魔搭社区（ModelScope）国内镜像加速；如果机器配置较老，还可以在设置里直接接入 AudioCpp-Desktop、qwentts.cpp 等 OpenAI 兼容的本地 TTS 服务，免去下载 4.5 GB 内置旁白模型。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/hafung/LocalVideoFactory/blob/main/docs/building.md |
| 安装包下载 | https://github.com/hafung/LocalVideoFactory/releases/latest |
| 演示样例 | https://github.com/hafung/LocalVideoFactory/blob/main/docs/demos/README.md |
| 演示视频 | https://github.com/user-attachments/assets/723e1f45-4b08-49d9-9ba9-29a704ffc896 |
| 口播功能说明 | https://github.com/hafung/LocalVideoFactory/blob/main/docs/talking-head.zh-CN.md |
| 相关讨论 | https://github.com/hafung/LocalVideoFactory/issues |

## 🖼️ 项目图片

![帧舟工作台：文案输入、成片预览与分镜卡片](https://raw.githubusercontent.com/hafung/LocalVideoFactory/main/docs/screenshots/studio.png)

![字幕分组编辑与短语高亮界面](https://raw.githubusercontent.com/hafung/LocalVideoFactory/main/docs/screenshots/captions.png)

## 💡 使用心得

- **以真实声音为时钟**：相比按固定字数或每镜 3 秒硬切的工具，帧舟先合成真实旁白并识别语音起止边界，再让字幕和画面切换跟着真实语速走，成片节奏自然很多。
- **开箱体验友好**：Windows x64 提供打包好的安装包，内置原生 C 推理引擎与 FFmpeg，不需要手动折腾 Python 或 CUDA 环境；首次准备模型前就可以把目录改到非系统盘并切到魔搭社区或 HF-Mirror 镜像。
- **老设备也能流畅用**：如果电脑是核显或 2–4 GB 显存笔记本，建议在「创作设置 → 本地 / 外部 TTS API」中直接填入本地 `AudioCpp-Desktop` 或 `qwentts.cpp` 的 `/v1` 地址，点一下测试连接就能自动拉取模型和音色列表，直接开始成片。

## 接入或使用示例

### 方式一：直接使用 Windows 安装包（推荐）

前往 [GitHub Releases](https://github.com/hafung/LocalVideoFactory/releases/latest) 下载最新的 `FrameSkiff-Setup-*-x64.exe` 安装运行即可。首次启动可在弹窗里选择模型保存盘符和国内镜像（HF-Mirror / ModelScope），或在「创作设置」中接入本地 OpenAI 兼容 TTS 服务（例如 `http://127.0.0.1:8080/v1`）。

### 方式二：从源码运行与构建

```bash
git clone https://github.com/hafung/LocalVideoFactory.git
cd LocalVideoFactory
pnpm install
pnpm typecheck
pnpm test
pnpm build
```

在 Windows PowerShell 中准备本地运行时并启动工作台：

```powershell
.\scripts\run-local-windows.ps1
```
