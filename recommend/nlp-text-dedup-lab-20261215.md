# 一个词出现三次，为什么投出了九票？用 Python 检查 SimHash 的权重

## 📌 项目信息

- **项目名称**：Anagnoraxis/nlp-text-dedup-lab
- **项目地址**：https://github.com/Anagnoraxis/nlp-text-dedup-lab
- **项目简介**：用四组 Python 实验学习中文相似检索、短文本去重、文档聚类和新闻近重复识别，并复盘一次 SimHash 实验结论的修正。

## ✍️ 推荐理由

写一个中文去重脚本时，最容易忽略的是每个词究竟投了几票。假设“天气”在一篇报道里出现三次。按出现次数逐次投一票，总贡献为三。如果每次投票又乘以总词频三，贡献就变成了九。两套方案即使都写着“等权”，结果也可能差很远。

这个教学项目保留了初版问题和修订记录。读者可以先拿纸笔算一遍，再对照八组实现，分别观察投票单位、词频和逆文档频率的影响。另三组实验展示 TF-IDF 相似检索、MinHash 与 LSH 去重、词向量聚类，便于比较“报道同一事件”和“文本近似重复”这两种判断。

SimHash 部分仅用 20 篇构造样本和按规则标注的 12 对正例。结果只适合解释本次实验，无法推断真实新闻库中哪种方案最好。项目由作者自荐，AI 主导实验实现和整理。代码采用 MIT 许可，新闻语料仅供教学实验，请勿商用。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 实验复盘 | [从投票单位检查初版结论](https://github.com/Anagnoraxis/nlp-text-dedup-lab/blob/main/README.md#L90) |
| 示例代码 | [八组 SimHash 方案](https://github.com/Anagnoraxis/nlp-text-dedup-lab/blob/main/exp2_simhash.py) |
