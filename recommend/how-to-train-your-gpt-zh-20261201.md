# 开源项目推荐｜How to Train Your GPT 中文版

## 📌 项目信息

- **项目名称**：l0K1ngg/how-to-train-your-gpt-zh
- **项目地址**：https://github.com/l0K1ngg/how-to-train-your-gpt-zh
- **项目简介**：用 PyTorch 从零手写并训练一个 GPT 的中文教程，每行代码都有「做什么、为什么」的中文注释，另含 LoRA / QLoRA / DPO 微调专题。

## ✍️ 推荐理由

这是英文开源教程 [How to Train Your GPT](https://github.com/raiyanyahya/how-to-train-your-gpt)（4k+ star，MIT 协议）的完整中文翻译。教程不调用现成的 `transformers`，而是从分词（BPE）、嵌入、RoPE 位置编码、多头注意力、RMSNorm 与 SwiGLU，一直写到训练循环、KV cache 与采样，最终得到一个 LLaMA 3 风格、约 1.51 亿参数的 GPT。

每章按「打比方 → 公式 → 逐行注释的代码 → 用真实数字演算」的顺序讲，只需要 Python 基础就能读。默认的迷你配置（约 1700 万参数）在 CPU 上几分钟就能训完。另有 7 篇微调专题，讲 LoRA、QLoRA、数据准备、全量微调、DPO，以及什么时候该用提示词而不是微调。

翻译只改注释和说明文字，代码保持原样可直接运行。译者补充了国内环境的配置（pip / Hugging Face 镜像、tiktoken 缓存、Windows 下 DataLoader 的坑），并用「📌 译注」标出原文中十几处错误或过时的说法，例如 RoPE theta 与长上下文的关系、LoRA 参数量计算、DPO 示例代码的问题等。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 英文原版 | https://github.com/raiyanyahya/how-to-train-your-gpt |
| 正文目录 | https://github.com/l0K1ngg/how-to-train-your-gpt-zh/tree/main/chapters |
| 微调专题 | https://github.com/l0K1ngg/how-to-train-your-gpt-zh/tree/main/fine-tuning |
