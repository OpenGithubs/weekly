# SciPlot Studio：纯本地生成 Nature / IEEE / NeurIPS 规范的 600 DPI Matplotlib 科研绘图源码

## 📌 项目信息

- **项目名称**：Dreamt-Deer-Waking-Fish/sciplot-studio（SciPlot Studio，作者自荐）
- **项目地址**：https://github.com/Dreamt-Deer-Waking-Fish/sciplot-studio
- **项目简介**：面向论文投稿的浏览器本地科研绘图规范工作台，内置 6 大顶刊尺寸与色盲友好配色，一键生成带中英逐字符混排修复与 `pdf.fonttype = 42` 可编辑矢量导出的 Matplotlib/Seaborn Python 源码。
- **项目图片**：https://raw.githubusercontent.com/Dreamt-Deer-Waking-Fish/sciplot-studio/main/assets/before_after_comparison.png

## ✍️ 推荐理由

用 Matplotlib 画论文配图时，默认样式往往要反复折腾半天才能过审：单栏/双栏物理毫米宽度不对导致字号缩放失真、中英混排时 Times New Roman 与宋体打架、负号 `-` 变成豆腐块乱码、导出 PDF 进 Illustrator 无法编辑文字。

SciPlot Studio 采用 MIT 协议开源，在浏览器本地实时预览并直接输出可直接运行的标准 Python 绘图源码，无需上传实验数据：

1. **6 大顶刊规范预设**：内置 Nature、Science、IEEE、NeurIPS、Cell 与国标论文单栏/双栏毫米画布、DPI 与线宽字号规范；
2. **中英混排与矢量可编辑修复**：生成代码默认内置中英文字体回退链、负号乱码修复（`axes.unicode_minus = False`）以及 `pdf.fonttype = 42` / `svg.fonttype = 'none'`，导出 600 DPI PDF/SVG 后可直接拖入 AI 精修；
3. **8 类高频科研图型 + 色盲安全色板**：支持分组柱状图、误差带折线、消融对比、热力图、箱线/小提琴图等，搭配 Okabe-Ito / NPG / AAAS / Lancet 色板实时预览。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线工作台 | [SciPlot Studio 本地科研绘图预览与源码生成](https://dreamt-deer-waking-fish.github.io/sciplot-studio/) |
| 开源仓库 | [GitHub (MIT License)](https://github.com/Dreamt-Deer-Waking-Fish/sciplot-studio) |
| 技术文章 | [Dev.to：解决 Matplotlib 顶刊字号、负号乱码与矢量字体嵌入问题](https://dev.to/novadevworks/stop-submitting-ugly-default-matplotlib-plots-to-natureieeeneurips-per-glyph-cjk-fix-pdf-fonttype-42-502c) |

## 🖼️ 项目图片

![Matplotlib 默认图与 SciPlot Studio 顶刊规范输出前后对比](https://raw.githubusercontent.com/Dreamt-Deer-Waking-Fish/sciplot-studio/main/assets/before_after_comparison.png)

![顶刊科研图型与色板预览总览](https://raw.githubusercontent.com/Dreamt-Deer-Waking-Fish/sciplot-studio/main/assets/contact_sheet_45_web.jpg)

## 💡 使用心得

实验数据无需粘进网页：在浏览器里选定目标期刊单/双栏尺寸、图型与色板后，直接复制右侧生成的 `.py` 脚本到本地替换 CSV 路径即可批量出图，特别适合赶 Deadline 统一全篇论文视觉风格。
