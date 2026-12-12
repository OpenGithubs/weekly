# 开源项目推荐｜Eikon：对 AI 编程助手友好的 React 项目脚手架

## 📌 项目信息

- **项目名称**：fmw666/eikon-react
- **项目地址**：https://github.com/fmw666/eikon-react
- **项目简介**：一条 `npx create-eikon-react` 命令生成 React 19 + Vite + Tailwind CSS v4 项目，自带一套 Cursor、Claude Code、Codex 等 AI 编程助手都能读懂的 `.agent/` 规则。

## ✍️ 推荐理由

用 AI 写前端时，AI 每次都按自己的习惯组织代码，项目很快就会变乱。Eikon 的思路是在脚手架阶段就把约定写成 AI 能读的文件：生成的项目里有一个 `.agent/` 目录，`rules/` 写硬性约束（架构边界、React 和 Tailwind v4 写法），`skills/` 写任务步骤（新增功能、新增页面、写测试）。这套协议不绑定某一家工具，人和 AI 从同一套约定出发。

其他值得关注的点：

- **Feature-first 架构**：按功能组织代码，并用 ESLint 强制约束模块之间的导入边界
- **一套代码三端运行**：生成时可选 Web、桌面端（Tauri 2）或移动端（Capacitor 6）
- **在线 Playground**：生成项目前先挑选参数，实时预览会得到哪些文件、运行效果如何
- **开箱即用的技术栈**：React Router v7、TanStack Query、Zustand、React Hook Form + zod、i18next（中/英）、Vitest，Supabase 可选
- **工程质量**：模板的可选项用标记块按需裁剪，e2e 测试会把「打包 → 安装 → 生成 → 构建」整条链路跑一遍

MIT 协议。我是该项目的作者 Austin（@fmw666），联系邮箱 fmw19990718@gmail.com。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 演示地址 | https://eikon.site |
| npm 包 | https://www.npmjs.com/package/create-eikon-react |
| `.agent/` 协议说明 | https://github.com/fmw666/eikon-react/blob/main/docs/agent-protocol.md |
| 多端目标说明 | https://github.com/fmw666/eikon-react/blob/main/docs/platform-targets.md |
