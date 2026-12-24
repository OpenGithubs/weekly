# 项目短标题:Forgetless，把超长输入压缩进大模型上下文预算的 Rust 库

## 📌 项目信息

- **项目名称**：forgetless
- **项目地址**：https://github.com/pzzaworks/forgetless
- **项目简介**：Rust 编写的大模型上下文管理库，把文本、代码、PDF 和图片切块、去重并用本地向量模型打分，只保留最重要的内容，结果不超过设定的 token 预算。
- **项目图片**：https://raw.githubusercontent.com/pzzaworks/forgetless/main/assets/forgetless.svg

## ✍️ 推荐理由

给大模型喂长文档或整个代码库时，内容常常超过上下文长度，简单截断会丢掉关键信息。Forgetless 的做法是：

1. **切块与去重**：支持文本、代码、PDF 和图片；
2. **本地打分**：用本地嵌入模型判断每块的重要性，不需要调用外部 API；可选的本地小模型可以为图片生成描述并整理输出；
3. **按预算保留**：设定上下文上限（例如 128k token），只保留优先级最高的内容；
4. **部署方式**：作为 crate 直接调用，也可以用 `--features server` 启动 HTTP 服务；支持 macOS Metal 和 NVIDIA CUDA 加速。

MIT 协议，发布在 crates.io。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://forgetless.pzza.works |
| crates.io | https://crates.io/crates/forgetless |

## 💡 使用心得

作者自荐（土耳其开发者，中文不是我的母语，见谅）。适合 RAG、长文档问答和智能体记忆等需要控制上下文长度的场景。

## 接入或使用示例

```rust
use forgetless::{Forgetless, Config};

let result = Forgetless::new()
    .config(Config::default().context_limit(128_000))
    .add(&large_content)
    .run()
    .await?;
```
