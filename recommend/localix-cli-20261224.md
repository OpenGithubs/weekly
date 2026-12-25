# 轻量终端编程智能体：llx

## 📌 项目信息

- **项目名称**：localixai/localix-cli
- **项目地址**：https://github.com/localixai/localix-cli
- **项目简介**：用 Rust 编写的开源编程智能体，单个 3.8 MB 二进制文件，可在终端、支持 ACP 的编辑器和 CI 中使用，可接入 DeepSeek 等模型。
- **项目图片**：https://raw.githubusercontent.com/localixai/localix-cli/main/docs/assets/demo.gif

## ✍️ 推荐理由

我是 llx 的作者。我测过的其他六个终端编程智能体，空闲时占用 74 到 873 MB 内存。llx 想把这部分开销降下来：在 Apple M5 上启动十次取中位数，9.5 毫秒后就能输入，空闲时占用 23 MB 内存（0.12.0，2026-12-21 测量，Linux 尚未测量）。测量脚本和原始数据都在仓库里，可以自己重跑。

它只给模型五个工具，阅读和搜索代码都通过 shell 完成，修改文件用补丁。命令默认在操作系统沙箱中运行，不能联网。并行的智能体是同一进程中的线程，每个约增加 1 MB 内存。模型可以直接用 DeepSeek 官方 API，也可以用 OpenRouter、ChatGPT 账号登录，或者本机的 Ollama 和 LM Studio。

也有不足：Windows 版还在测试阶段，而且没有沙箱，每条命令都会先询问；详细文档目前只有英文，中文只有 README。项目采用 MIT 许可证。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 中文说明 | https://github.com/localixai/localix-cli/blob/main/README.zh-CN.md |
| 在线文档 | https://cli.localix.ai/docs |
| 测量数据 | https://github.com/localixai/localix-cli/blob/main/benchmark/weight/README.md |

## 🖼️ 项目图片

![llx 修复失败的测试并并行运行两个智能体](https://raw.githubusercontent.com/localixai/localix-cli/main/docs/assets/demo.gif)

## 快速体验

```bash
curl -fsSL https://llx.sh/install | sh
export DEEPSEEK_API_KEY=你的密钥
cd your-project
llx --provider deepseek -m deepseek-flash
```
