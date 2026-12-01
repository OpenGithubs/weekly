# 多框架流式 Markdown 渲染：Markstream

## 📌 项目信息

- **项目名称**：Simon-He95/markstream-vue
- **项目地址**：https://github.com/Simon-He95/markstream-vue
- **项目简介**：面向 AI 对话和长回复的多框架流式 Markdown 渲染器，支持随输出增量渲染代码块、图表和数学公式。
- **项目图片**：https://raw.githubusercontent.com/Simon-He95/markstream-vue/main/docs/public/logo.svg

## ✍️ 推荐理由

AI 回复通过 SSE 或 WebSocket 分段抵达时，代码围栏、列表和公式可能还没写完。Markstream 能在接收数据的同时渲染这些中间态，减少语法补齐时的界面跳动，并在流结束后按完整内容渲染。Vue 版可按需接入 Mermaid 图表、KaTeX 公式和增强代码块，适合包含代码或图表的长回复。

项目以 MIT 协议开源。同一仓库提供 Vue 3 / Nuxt、React / Next.js、SolidJS、Svelte、Angular、Vue 2 和 Octane 的渲染包，以及框架无关的解析器和流式工具。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | [中文文档](https://markstream.simonhe.me/zh/) · [框架接入指南](https://markstream.simonhe.me/zh/frameworks/) |
| 演示地址 | [Playground](https://markstream-vue.simonhe.me/) · [可分享的测试页](https://markstream-vue.simonhe.me/test) |
| 相关讨论 | [GitHub Discussions](https://github.com/Simon-He95/markstream-vue/discussions) |

## 🖼️ 项目图片

![Markstream 信息图渲染示例](https://raw.githubusercontent.com/Simon-He95/markstream-vue/main/docs/public/screenshots/infographic-demo.png)

## 💡 使用心得

可以先在 Playground 播放一段含代码块的回复，观察代码围栏闭合前后的效果。接入已有 AI 对话时，把每次收到的文本增量追加到消息内容，再将累计字符串传给渲染器即可。

## 接入或使用示例

在 Vue 3 项目中安装：

```bash
pnpm add markstream-vue
```

下面的组件接收父组件传入的累计 Markdown 文本。每收到一段 SSE 或 WebSocket 文本增量，就更新 `content`。收到流结束信号后，将 `final` 设为 `true`。

```vue
<script setup lang="ts">
import MarkdownRender from 'markstream-vue'
import 'markstream-vue/index.css'

defineProps<{
  content: string
  final: boolean
}>()
</script>

<template>
  <MarkdownRender :content="content" :final="final" />
</template>
```
