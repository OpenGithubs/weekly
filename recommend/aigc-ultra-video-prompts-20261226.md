# 用同一张首帧比较两种视频模型的运镜

## 📌 项目信息

- **项目名称**　aigc-ultra-video-prompts
- **项目地址**　[仓库](https://github.com/yygmind/aigc-ultra-video-prompts)
- **项目简介**　整理视频提示词、样片索引和本地参数检查脚本，方便创作者在生成前检查镜头计划，生成后对照同一场景的不同版本。

## ✍️ 推荐理由

作者自荐。比如要拍一个穿过门框走向海边的镜头，可以把两段样片都停在第 1.5 秒，观察画面里还剩多少门框。这个细节能帮你判断推进速度是否符合预期。

项目的 matched-pairs.csv 列出了 33 组用相同首帧和提示词生成的样片。可用首帧哈希和提示词从原始索引重新分组。其他参数和随机种子未必一致，适合逐镜分析，不能据此给模型排名。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 演示地址 | [AI Video Prompt Generator](https://prompt.aigcultra.com/ai-video-prompt-generator) |
| 样片对照 | [穿门到海边的镜头](https://prompt.aigcultra.com/compare/kling-vs-gemini-omni#beach-door) |

## 使用示例

先在浏览器里把动作拆成时间段，复制提示词，再在仓库根目录运行下面的命令，比较 10 秒片长和 3 张参考图在不同预设下的限制。检查脚本不调用视频生成服务。

```sh
node scripts/validate-prompt.mjs --compare --duration 10 --images 3
```
