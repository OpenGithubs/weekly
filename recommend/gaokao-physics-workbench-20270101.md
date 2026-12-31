# 物理工作台：全离线高考物理原生 Android 应用与双栏 A4 出卷器

## 📌 项目信息

- **项目名称**：luozong206-beep/gaokao-physics-workbench
- **项目地址**：https://github.com/luozong206-beep/gaokao-physics-workbench
- **项目简介**：零后端、零广告、全离线的高中物理原生 Android 复习工作台（Kotlin + Jetpack Compose + OpenCV/ONNX + KaTeX），附带免下载浏览器双栏 A4 出卷器。
- **项目图片**：https://raw.githubusercontent.com/luozong206-beep/gaokao-physics-workbench/main/docs/social-preview.png

## ✍️ 推荐理由

针对高中物理学习与教学中的常见痛点（刷题 App 广告繁多、断网无法使用、拍照搜题依赖云端、老师排一份带图双栏 A4 试卷费时费力），本项目采用 **Kotlin + Jetpack Compose + Room + OpenCV + ONNX Runtime** 构建了一套完全零后端、全离线、MIT 协议开源的高中物理学习与出卷工具链。

核心技术与实用亮点：

- **120Hz 混排公式引擎**：简单线性公式与物理下标由原生 `NativeMathFormatter` 直接渲染（零 WebView 开销），复杂 2D LaTeX 与动画 SVG 按需路由至池化的离线 **KaTeX v0.16.11**（内置 20 个 `.woff2` 字体）。
- **受自动化测试守卫的物理矢量图**：内置人教版 6 册完整知识树、**130 张教材级 KP 物理 SVG 概念图**与 **69 张题库矢量图**（`v7.0.3` 刚重绘 13 张残缺真题扫描图并修正左手定则、全反射介质顺序等多项物理方向错误）。所有 SVG 均通过严格 XML 解析、全局 `<marker>` ID 互斥及物理几何回归断言。
- **端侧离线拍题与复习闭环（`feature_vision`）**：本地运行 `quad_detect.onnx` 四角矫正 → 红蓝笔迹擦除 → **PP-OCRv4** 检测与识别 → 自动推荐考点与艾宾浩斯间隔复习（`1→3→7→15→30` 天）。
- **27 项交互物理实验室**：含手机加速度计/陀螺仪实验与 16 kHz 麦克风实时 FFT 频谱分析，以及打点纸带、游标卡尺、电路连线等虚拟仿真。
- **新增独立离线双栏 A4 出卷器（`paper-builder/`）**：面向物理老师与大学生家教，浏览器打开一次后即可离线组卷、导出无损矢量双栏 A4 PDF 与独立教师答案页，并生成与 Android App 字节级互通的 `PHYSQ1` 二维码口令（CRC-32 校验）。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/luozong206-beep/gaokao-physics-workbench/blob/main/README.md |
| 英文简介 | https://github.com/luozong206-beep/gaokao-physics-workbench/blob/main/README_EN.md |
| 演示地址 | https://luozong206-beep.github.io/gaokao-physics-workbench/paper-builder/ （离线双栏 A4 出卷器） |
| 网页刷题 | https://luozong206-beep.github.io/gaokao-physics-workbench/pwa/ |
| 安装包下载 | https://github.com/luozong206-beep/gaokao-physics-workbench/releases/tag/v7.0.3 |
| 相关讨论 | https://zhuanlan.zhihu.com/p/2120216113854403402 |

## 🖼️ 项目图片

![物理工作台宣传封面](https://raw.githubusercontent.com/luozong206-beep/gaokao-physics-workbench/main/docs/social-preview.png)

| 学习总览（浅纸水墨） | 6 册立体教材书架 | 教材级物理 SVG 概念图 |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/luozong206-beep/gaokao-physics-workbench/main/docs/screenshots/01-home.png" width="220" alt="学习总览"/> | <img src="https://raw.githubusercontent.com/luozong206-beep/gaokao-physics-workbench/main/docs/screenshots/02-knowledge-books.png" width="220" alt="立体教材书架"/> | <img src="https://raw.githubusercontent.com/luozong206-beep/gaokao-physics-workbench/main/docs/screenshots/03-kp-svg-detail.png" width="220" alt="SVG概念图"/> |

## 💡 使用心得

- **学生自用**：直接下载 Releases 中唯一通用安装包 `app-debug-universal.apk`（125.34 MB，Android 7.0+，含全 ABI 与离线 ONNX 模型），飞行模式下即可完成刷题、查公式、做实验与拍题归档。
- **教师 / 家教出卷**：无需安装 App，直接打开 [paper-builder](https://luozong206-beep.github.io/gaokao-physics-workbench/paper-builder/)，选择「广东 14 题模考」等预设模板或按册别/题型筛选，一键打印双栏 A4 PDF（自动分离学生卷与教师答案页，卷头附 `PHYSQ1` 二维码供学生导入 App）。
- **隐私安全**：零内置第三方密钥，可选的 AI 助教兼容 DeepSeek / OpenAI 接口，由用户自行填报并通过 Android Keystore（AES-256-GCM）加密存储于本机。

## 快速构建与校验

```powershell
# 一键执行 38 项数据/SVG 校验 -> 同步资源 -> 运行 JUnit 单元测试 -> 打包唯一通用 APK
powershell -ExecutionPolicy Bypass -File .\scripts\build-native-android.ps1
```

> 关联自荐 Issue：#488
