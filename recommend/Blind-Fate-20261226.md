# Blind Fate，让不懂代码的人也能长期维护自己用 AI 开发的软件

## 📌 项目信息

- **项目名称**　Evilpeach1/Blind-Fate
- **项目地址**　https://github.com/Evilpeach1/Blind-Fate
- **项目简介**　一个给 AI 编程用的 Python 内核。换个 AI 接手自己的软件，可以让它单独加功能，也能请它拿以前的例子证明老功能还好好的。

## ✍️ 推荐理由

我想把写软件的聊天记录删了，过半年再找另一个 AI 接着做。

这里面有个麻烦。你跟上一个 AI 调了半天才弄对的事，过了半年，你自己也未必能一件一件说清楚。等它又出错了，你倒是一眼就认得出来。

举个例子。做记账工具时，你把自己的 500 块从一张卡转到另一张卡。软件把它当成一笔收入。你知道错了，找 AI 修好了。后来换个模型加一张年报，收入又多出来 500 块。

我做 Blind Fate，希望把你上次怎么试出这个错的过程留在项目里。以后谁写年报，都可以先把这笔账算给你看。哪怕你读不懂代码，也能判断这次算得对不对。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 中文说明 | [为什么做 Blind Fate](https://github.com/Evilpeach1/Blind-Fate/blob/main/README.zh-CN.md) |
| 项目交接 | [开新对话时，第一条消息怎么写](https://github.com/Evilpeach1/Blind-Fate/blob/main/README.zh-CN.md#给-ai-的第一条消息) |
| 试一试 | [记账例子的完整脚本](https://gist.github.com/Evilpeach1/63dc1bb459ec9afcd53217976292932f#file-handoff-py) |
| 插件示例 | [给现有程序加一张报表](https://github.com/Evilpeach1/Blind-Fate/tree/main/examples/report) |

## 💡 使用心得

我会在刚把问题改对的时候，顺手多说一句。

> 把刚才出错的例子和正确结果放进项目里，写上为什么这样算。以后我换个 AI，把哪条命令发给它就能再试一次？

如果年报只需要读算好的结果，可以单独写个插件。真要改原来的规则，Blind Fate 可以拿存下来的记录重算，逐条核对。但以前没遇到过的情况，还得你和 AI 一起想例子。

## 接入或使用示例

把 [handoff.py](https://gist.github.com/Evilpeach1/63dc1bb459ec9afcd53217976292932f#file-handoff-py) 保存到空目录，用 Python 3.12 或 3.13 从这个目录执行以下命令。

```sh
git clone https://github.com/Evilpeach1/Blind-Fate.git
cd Blind-Fate
git checkout --detach e487a22d7ef52821f1fc3b37cd76839dcb03b18d
python -B -X utf8 ../handoff.py
```

```text
Original income: 3000
After the edit: 3500
Original rules: OK
Edited rules: mismatch_at_2
```

第一笔工资没问题，第二笔转账算错了。脚本用的都是虚构数据，只在本机运行。

项目采用 MIT 许可。[模块文档](https://github.com/Evilpeach1/Blind-Fate/blob/main/docs/plugins.md)里还有完整的安装和卸载步骤。
