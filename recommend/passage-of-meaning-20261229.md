# 词渡：顺着带年份的原句，看一个汉语词怎么变了意思

## 📌 项目信息

- **项目名称**：yuzhang-zhong/passage-of-meaning
- **项目地址**：https://github.com/yuzhang-zhong/passage-of-meaning
- **项目简介**：查一个汉语词在不同年代的用例，每条都带原句、年份和出处，可以点回去核对。
- **项目图片**：https://raw.githubusercontent.com/yuzhang-zhong/passage-of-meaning/main/social-screenshots/01-home-hero.png

## ✍️ 推荐理由

我是作者。「文明」在《周易》里是「天下文明」，到 1902 年梁启超写「学其文明技术」，说的已经不是一回事了。我想把这种变化摆在一条时间轴上，让人自己读原句，不用只听一个结论。

没找到合格材料的义项会直接留空。年份也只说明那时已经有人这么用，不代表最早出现。

现在有 188 个词条，精校过的只有文明、同志、平台、粉丝这 4 个，其余在界面上标着研究中或待核证。要引用的话，请先回到原始出处核对。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 项目主页 | https://yuzhang-zhong.github.io/passage-of-meaning/zh/ |
| 中文 README | https://github.com/yuzhang-zhong/passage-of-meaning/blob/main/README.zh-CN.md |

## 🖼️ 项目图片

![词渡首页](https://raw.githubusercontent.com/yuzhang-zhong/passage-of-meaning/main/social-screenshots/01-home-hero.png)

## 接入或使用示例

完整词表要在本地跑，装好 Node.js 和 pnpm 就行，不用数据库，也不用模型 API key。

```bash
git clone https://github.com/yuzhang-zhong/passage-of-meaning.git
cd passage-of-meaning
pnpm install --frozen-lockfile
pnpm dev
```
