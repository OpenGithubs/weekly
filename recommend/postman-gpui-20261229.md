# Rust+GPUI 原生接口客户端与后端 HTTP+SQL E2E 测试工具:postman-gpui

## 📌 项目信息

- **项目名称**：847850277/postman-gpui
- **项目地址**：https://github.com/847850277/postman-gpui
- **项目简介**：基于 Rust 与 Zed 同款 GPUI 打造的跨平台原生接口客户端及单二进制 CLI/MCP，免登录免 Electron，用纯文本 YAML 串联 HTTP 请求与 SQLite/MySQL/PostgreSQL 落库断言。
- **项目图片**：https://raw.githubusercontent.com/847850277/postman-gpui/main/assets/readme/e2e-demo.gif

## ✍️ 推荐理由

后端写完接口做回归测试或让 AI 补 E2E 时，最常遇到两个痛点：
1. 只测 HTTP 200，接口返回 201 但数据库里落错数据（比如金额差 1 分）根本发现不了；
2. 让 AI 自由写测试脚本太脆、不好维护，直接把数据库权限交给 AI 又担心误改表。

**Postman GPUI** 把日常原生桌面接口调试（无 Electron、免账号登录、基于 Rust + GPUI）和后端多接口业务链路 E2E 结合到了一套工具链里：
- 区别于 Playwright 覆盖浏览器 UI 层，它专注后端业务场景（例如登录 → 选品 → 下单 → 回读验证），用纯文本 `.flow.yaml` 同时断言 HTTP 请求/响应与 SQLite / MySQL / PostgreSQL 任意落库字段；
- 纯 Rust 单二进制 `postman-g` 内置原生 MCP，只给 Codex / Claude Code / Cursor 暴露 `schema`（查 Flow 规范）、`check`（离线校验，不发请求不连库）、`run`（执行）三个受控工具，SQL 默认只读且支持 `--policy` 限权；
- 同一份纯文本用例可直接进 Git 做 PR 评审，并在 CI（支持 Homebrew / PowerShell / Bash / Linux ARM64 及 GitHub Actions `setup-postman-g`）中零改动跑回归。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/847850277/postman-gpui/blob/main/README-zh.md |
| 演示地址 | https://github.com/847850277/postman-gpui/blob/main/assets/readme/e2e-demo.mp4 |
| 相关讨论 | https://www.v2ex.com/t/1268266 |
| 其他仓库 | https://github.com/847850277/setup-postman-g |

## 🖼️ 项目图片

**23 秒后端 E2E 实战演示（Codex 校验 HTTP → SQLite 落库金额 → HTTP 回读，并拦住差 1 分的 Bug）：**

![23 秒后端 E2E 演示](https://raw.githubusercontent.com/847850277/postman-gpui/main/assets/readme/e2e-demo.gif)

**Rust + GPUI 原生桌面端导览：**

![桌面端界面导览](https://raw.githubusercontent.com/847850277/postman-gpui/main/assets/readme/tour-zh.gif)

## 💡 使用心得

- 桌面端基于 GPUI 原生渲染，打开即用、没有强制云同步和登录墙，本地调试非常轻量；
- 配合 `postman-g mcp` 让 Codex / Claude Code 自动补后端接口 + 落库回归用例后，既能直接在 PR 里 Review 清晰的 YAML diff，又不用担心 AI 乱改库。

## 接入或使用示例

两行接入 Codex / Claude Code：

```sh
brew install 847850277/tap/postman-g
codex mcp add postman-flow -- postman-g mcp --root .
```

离线静态校验 Flow（不发请求、不连库）：

```sh
postman-g check checkout.flow.yaml
```
