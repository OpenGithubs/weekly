# 浏览器原生的企业文件预览组件：File Viewer

## 📌 项目信息

- **项目名称**：flyfish-dev/file-viewer
- **项目地址**：https://github.com/flyfish-dev/file-viewer
- **项目简介**：面向企业后台、内网和私有化系统的纯前端文件预览组件。无需服务端转码，即可在浏览器中预览 Office、PDF/OFD、CAD、压缩包、邮件等业务附件。
- **项目图片**：https://raw.githubusercontent.com/flyfish-dev/file-viewer/main/docs/public/_media/logo.png

## ✍️ 推荐理由

企业后台、OA、知识库和工单系统经常要预览 Word、Excel、PDF、OFD 发票、DWG 图纸、压缩包和邮件附件。如果为此再搭一套转码服务，或者把内部文件传到第三方，既增加部署成本，也不适合内网和私有化环境。

File Viewer 把解析和渲染放在浏览器里完成。Worker、WASM、字体和 vendor 资源都可以自托管，适合私有 CDN、Docker 和离线网络。当前源码登记了 275 个扩展名（225 个稳定、50 个实验）和 47 条预览链路，覆盖 Office、PDF、OFD、Typst、CAD、STEP、XMind、压缩包、邮件、绘图、音视频、代码、Adobe 设计文件、DICOM 等；重型引擎只在命中对应格式时加载。

它提供 Vanilla JS / Web Component，以及 Vue 3、Vue 2.7/2.6、React 16.8–19、Svelte、jQuery 的原生组件，参数、事件和 controller API 尽量保持一致。8 个 `*-full` 包内置已发布的 `preset-all` 兼容基线（221 个扩展名、32 条预览链路）；Adobe 设计、DICOM、数字签名、二进制检查和 IFC 等专业能力需显式安装，不会悄悄进入现有 Full 包。

项目自有源码采用 Apache-2.0。需要注意的是，DWG/DWF/DWFX 运行时（`@flyfish-dev/cad-viewer`、`dwf-viewer`）采用 AGPL-3.0-only，使用或分发 CAD 能力时需遵守该许可证。最新稳定版为 v3.3.7（2026 年 11 月 26 日发布）。仓库目前约 3.1k Star；npm 上 `@file-viewer/core` 近一周下载 37k+（统计区间 2026-11-24 至 2026-11-30）。另有独立的 [Flutter SDK](https://github.com/flyfish-dev/file-viewer-flutter) 处于开发预览（`0.1.0-dev.2`）。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://doc.file-viewer.app |
| 项目官网 | https://file-viewer.app |
| 演示地址 | https://demo.file-viewer.app |
| 格式矩阵 | https://doc.file-viewer.app/guide/formats |
| 相关讨论 | https://github.com/flyfish-dev/file-viewer/discussions |
| 其他仓库 | [File Viewer Flutter](https://github.com/flyfish-dev/file-viewer-flutter) |

## 🖼️ 项目图片

![File Viewer 中文界面实录，展示 DOCX 季度报告、PPTX 放映、DWFx 图纸缩放和 GLB 模型旋转](https://raw.githubusercontent.com/flyfish-dev/file-viewer/main/docs/public/_media/file-viewer-demo-v3-zh.webp)

## 💡 使用心得

接入时建议先按场景选包，而不是一上来就追求全部 275 种扩展名。常见的 Office / PDF 预览用 `@file-viewer/vue3-full` 或 `@file-viewer/preset-office` 即可；工程图纸、DICOM、设计文件再按需加 renderer。使用 Full 包时，记得把同版本的 Worker、WASM、字体等运行时资产发布到应用旁边（Vite 可用官方插件自动复制），缺资产时会出现“包装了但格式打不开”的情况。

它是预览器，不是编辑器。字体、厂商私有特性、加密文件和超大文件都会影响还原度或内存占用，上线前最好用自己业务里的真实附件做一轮核对。格式矩阵里列出的扩展名，不代表该类型下每一份文件都能达到相同完整度。

## 接入或使用示例

新项目可以先用 CLI 生成可运行示例：

```bash
npm create file-viewer@latest my-viewer
```

已有 Vue 3 项目可直接安装 Full 包：

```bash
npm i @file-viewer/vue3-full
```

```ts
import { createApp } from 'vue'
import App from './App.vue'
import FileViewer from '@file-viewer/vue3-full'

createApp(App).use(FileViewer).mount('#app')
```

```vue
<file-viewer url="/files/report.docx" />
```

给预览容器设置高度，并确保浏览器能访问到文件地址；跨域文件需要相应的 CORS 头。也可以传入 `File` 对象，而不是 URL。更多框架的接入方式和资产部署说明见[快速开始](https://doc.file-viewer.app/guide/quickstart-vue3)与[发布与分发](https://doc.file-viewer.app/guide/distribution)。
