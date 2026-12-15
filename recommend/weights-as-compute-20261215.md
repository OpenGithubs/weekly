# 把 145.5 GiB 的 MoE 权重留在 SSD/RAM，每个 token 只取 258 个专家

## 📌 项目信息

- **项目名称**：adetion/Weights-As-Compute（作者自荐，MIT 开源，独立项目，与 DeepSeek 官方无关）
- **项目地址**：https://github.com/adetion/Weights-As-Compute
- **项目简介**：面向全尺寸 DeepSeek V4-Flash 形态 MoE 的开源研究平台：约 145.5 GiB 权重留在 SSD/内存，按 token 分页 43×6=258 个路由专家，附可替换 GEMV 接缝、JEDEC 校准 DRAM/PIM 仿真与预注册 T1–T6 实验。
- **项目图片**：https://adetion.github.io/Weights-As-Compute/figures/og_card.png

## ✍️ 推荐理由

全尺寸 DeepSeek V4-Flash 按本仓口径约 145.5 GiB 权重，单机内存放不下；但每个 token 只路由 43 层 × 6 = 258 个专家。我做这个项目，是想把「权重留在内存/存储层次里按需取用」这条路做成一个能跑、能复现、能被证伪的测量平台，而不是只停留在架构 PPT。

软件层是实际可跑的：自建有界 RAM arena + SSD 分页器，专家在盘上保持 MXFP4，带租约/校验/预取、直接 I/O、崩溃一致性和离线审计。213 项 pytest、6 个 CI 脚本全绿（GitHub Actions 可复查）；合成与 mock-real 路径的分页 logits 与常驻 oracle 逐位一致。硬件方向我刻意只做可替换的接缝和标注清楚的研究：JEDEC 手推微基准校准的命令级 DRAM/PIM 仿真、T1–T6 预注册（64 seeds、哈希冻结），以及可综合的 RTL 参考。

最想推荐的其实是证据标注方式：项目把结论分成已实现 / MODEL_ONLY / SIMULATED / DESIGNED / 缩比外推 / 厂商门禁，失败结果也保留（S4 未通过、T6 batch-1 为 null）。目前真实 checkpoint 全量整跑（M1/M2）还需服务器，FPGA/DRAM-PIM 上板需厂商硬件，RTL 只做了静态 elaborate/综合、未功能仿真——这些边界都写在 README 和项目主页上，不把愿景当实测。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 项目主页 | https://adetion.github.io/Weights-As-Compute/zh.html |
| 英文主页 | https://adetion.github.io/Weights-As-Compute/ |
| Press Kit | https://adetion.github.io/Weights-As-Compute/press.html |
| 白皮书 | https://github.com/adetion/Weights-As-Compute/blob/main/docs/WHITEPAPER.md |
| Stage 2 结果 | https://github.com/adetion/Weights-As-Compute/blob/main/docs/TOP_VENUE_RESULTS.md |
| 独立复现 issue | https://github.com/adetion/Weights-As-Compute/issues/1 |

## 🖼️ 项目图片

![Weights-As-Compute](https://adetion.github.io/Weights-As-Compute/figures/og_card.png)

## 💡 使用心得

现在合适合成/mock-real 路径的复现、DRAM/PIM 模拟器的假设审查、RTL 静态检查，以及分页接口/GEMV 接缝的代码审查；还不适合期待「笔记本跑全尺寸真实模型 tok/s」的场景——那要等 M1/M2。运行时最基本的检查是 `pytest -q tests/`；想复现 Stage 2 仿真研究，需要预留足够的 CPU 时间。

## 接入或使用示例

```bash
git clone https://github.com/adetion/Weights-As-Compute.git
cd Weights-As-Compute
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
pytest -q tests/

# 复现预注册的 Stage 2 仿真研究（SIMULATED，非硅实测）
python scripts/experiments_stage2.py \
  --config configs/v4flash.json --dram configs/pud_dram.json \
  --batch 1,8,64 --seeds 64 --out build/stage2.json
```
