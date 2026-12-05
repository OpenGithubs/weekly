# TheoremOS 的 Lean 4 证明工作台与 Linux CLI

## 📌 项目信息

- **项目名称**：HuggingMath/theorem-os-harness
- **项目地址**：https://github.com/HuggingMath/theorem-os-harness
- **项目简介**：西湖大学 WestlakeNLP 的开源 Lean 4 工作台与 CLI。可以核对数学题如何写成 Lean，回看证明尝试，并检查提交是否覆盖原题的全部 Lean 目标。
- **项目图片**：https://raw.githubusercontent.com/HuggingMath/theorem-os-harness/4c0e18f6d281ea738ab0b5b61c7dcf1533edfe89/docs/assets/workbench-desktop-en.png

## ✍️ 推荐理由

用 AI 形式化数学问题时，研究者首先要确认 Lean 声明保留了哪些假设和目标。TheoremOS 工作台把原题、待审的 Lean 声明、候选证明和核验记录放在一起。研究者确认题面后，可以沿着留下的报错和修改回看证明过程。最终验收针对固定的 Lean 目标进行。

12 月 4 日发布了首个 Rust CLI 安装包，支持 x86-64 Linux（glibc）。可以下载后离线回放一个完整的 Lean 案例。源码采用 AGPL-3.0-only。托管版运行新题需要预览权限和兼容的模型密钥。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 安装包 | [Rust CLI v0.1.0](https://github.com/HuggingMath/theorem-os-harness/releases/tag/rust-cli-v0.1.0) |
| 演示地址 | [免登录中文演练](https://app.theoremos.top/practice.html?lang=zh) |
| 视频介绍 | [B 站演示](https://www.bilibili.com/video/BV1VEkrz8Ecj/) |
| 复跑步骤 | [GitHub 公告](https://github.com/HuggingMath/theorem-os-harness/discussions/101) |

## 🖼️ 项目图片

![TheoremOS 工作台](https://raw.githubusercontent.com/HuggingMath/theorem-os-harness/4c0e18f6d281ea738ab0b5b61c7dcf1533edfe89/docs/assets/workbench-desktop-en.png)

## 💡 使用心得

从发行页下载并校验安装包后，实跑了自然数加零的示例。Lean 拒绝了第一个预置候选。补齐证明的第二个候选通过了 `n + 0 = n` 和 `0 + n = n` 两项原始目标。读者可以在 `replay/summary.json` 查看总结果，在 `replay/result.json` 查看每项的核验结果。

## 接入或使用示例

安装 Git、Bubblewrap、Lean 4.36.0。下载发行页的 CLI 压缩包和同名校验文件后，在下载目录执行：

```sh
sha256sum --check theorem-os-x86_64-linux-gnu-7fca2fe79ab2.tar.gz.sha256
tar -xzf theorem-os-x86_64-linux-gnu-7fca2fe79ab2.tar.gz
./theorem-os-x86_64-linux-gnu-7fca2fe79ab2/bin/theorem-os example replay --dir ./replay
```

预置回放无需 Mathlib、帐号或模型密钥。推荐由西湖大学 WestlakeNLP 的 TheoremOS 项目方提交，稿件由 Codex 协助整理。
