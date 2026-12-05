# 项目短标题:rust-anything，把应用逐块迁到 Rust，每一步都和原程序对照验证

## 📌 项目信息

- **项目名称**：rust-anything
- **项目地址**：https://github.com/erkamyaman/rust-anything
- **项目简介**：先录下原程序在大量输入上的输出，再让你或编程智能体写 Rust 版本，逐条回放对比，全部一致才算完成。支持 TypeScript、Python、Go、Ruby、Java 等 11 种语言。
- **项目图片**：https://raw.githubusercontent.com/erkamyaman/rust-anything/main/docs/assets/prettier.gif

## ✍️ 推荐理由

用 Claude Code、Codex 这类智能体把代码"改写成 Rust"很容易，难的是证明改完之后行为没变：四舍五入、Unicode、错误类型、map 顺序这些细节，往往上线后才暴露。

rust-anything 不自己翻译代码，而是负责验证：

1. **录制**：运行原程序，把每个函数在边界用例和你自己的输入上的返回值录下来；
2. **移植**：由你或编程智能体写 Rust 版本（自带 MCP 服务器和 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 的配置）；
3. **回放对比**：逐条回放，有差异就指出第一个不同的字节；
4. **门禁**：fmt、clippy、测试、禁止 unsafe、禁止为了通过而削弱测试。

原程序一行不改，可以只迁一个慢函数，调用方通过自动生成的绑定（napi-rs、PyO3 等）继续用原来的 API。也能录制整个应用的副作用（SMTP、webhook），重写版本多发一封邮件也会被发现。

真实案例：Prettier 移植到 Rust 后，格式化同样 59 个真实文件，3.63 秒对 0.20 秒，输出逐字节一致。

MIT 协议，单个二进制，支持 macOS、Linux、Windows。开源 18 天获得 1.3 万 star、1100 多个 fork、81 位贡献者。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://rustanything.ai |
| 中文 README | https://github.com/erkamyaman/rust-anything/blob/main/docs/README_ZH.md |
| 视频介绍 | https://youtu.be/eUHyQO6tuHk |
| 相关讨论 | https://www.producthunt.com/products/rust-anything |

## 🖼️ 项目图片

![Prettier 与其 Rust 移植版格式化同样的 59 个文件：3.63 秒对 0.20 秒，输出逐字节一致](https://raw.githubusercontent.com/erkamyaman/rust-anything/main/docs/assets/prettier.gif)

## 💡 使用心得

作者自荐（土耳其开发者，中文不是我的母语，见谅）。适合想把性能热点迁到 Rust、又不想整体重写的项目：先用 `rust-anything profile` 找到最慢的函数，只迁这一个。

## 接入或使用示例

```bash
cargo install rust-anything      # 或 npm install -g rust-anything
rust-anything setup              # 为 Claude Code / Codex / Cursor 等注册 MCP 和技能
rust-anything profile . -- node app.js
rust-anything bridge . src/slug.ts
rust-anything gate rust/slug-rs
```
