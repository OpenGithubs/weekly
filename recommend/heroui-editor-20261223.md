# 用 HeroUI 组件做的富文本编辑器：HeroUI Editor

## 📌 项目信息

- **项目名称**：heroui-editor
- **项目地址**：https://github.com/tszones/heroui-editor
- **项目简介**：给 React 项目用的开源富文本编辑器，工具栏、菜单和块样式全部由 HeroUI v3 组件构成，底层基于 Lexical，支持表格、评论、修改建议和 Markdown 导入导出。

## ✍️ 推荐理由

heroui-editor 是一个 MIT 协议的 React 富文本编辑器（React 19 + HeroUI v3 + Lexical）。它的特别之处是界面本身就是 HeroUI 组件：如果项目已经在用 HeroUI，编辑器放进去不用再调一套样式，会跟着现有主题走。

功能上覆盖表格（合并单元格、列宽）、图片、代码块、Mermaid、KaTeX 公式、评论和逐条接受/拒绝的修改建议，支持 Markdown 与 HTML 导入导出。评论和修改建议直接作为 Lexical 节点存在文档里，跟着文字移动、支持撤销，不需要额外后端服务。

工具栏、菜单和块样式可以从组件 registry 复制进自己的项目修改。界面有简体中文，拼音选词时按回车不会误触菜单。当前版本 0.12.0，核心 MIT 开源（另有可选 Pro 付费组件）。我是作者。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://heroui-editor.tszones.com/docs |
| 演示地址 | https://heroui-editor.tszones.com/zh-CN/playground?preset=full |
| 相关仓库 | https://github.com/tszones/heroui-editor |

## 💡 使用心得

建议先在在线 playground 的 full 预设里试工具栏、评论和修改建议；在自己的 HeroUI 项目里安装后直接渲染 Editor 组件即可，外观跟随项目已有的 HeroUI 主题。需要改工具栏或菜单时，可以从 registry 把对应的组件文件复制进项目里改，不必等上游发版。项目还很新（0.12.0），遇到问题可以直接在 GitHub 提 Issue。

## 接入或使用示例

```bash
npm install heroui-editor
```

```tsx
import { Editor } from 'heroui-editor';

export function Demo() {
  return <Editor ariaLabel="笔记" className="h-56" />;
}
```
