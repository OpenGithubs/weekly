# AI 编程工具协作：BoxZ Office

## 📌 项目信息

- **项目名称**：Atomheart-Father/BOXZ-Office
- **项目地址**：https://github.com/Atomheart-Father/BOXZ-Office
- **项目简介**：一个 Mac App 加本机小服务，让 Claude Code、Codex、OpenCode、Pi、Antigravity、DeepSeek Harness 一起干活，窗口、模型和账号都用原来的。
- **项目图片**：https://raw.githubusercontent.com/Atomheart-Father/BOXZ-Office/master/.github/media/tour-zh.gif

## ✍️ 推荐理由

同时用好几个 AI 编程工具的人，常常要在它们之间来回复制粘贴：把这个工具的结果贴给那个工具审，额度用完了再把上下文搬到另一个窗口。BoxZ Office 不替换这些工具，而是补上它们之间缺的那一层：跨工具的通信、岗位、成果和资源。

- **互相写信**：各工具的会话直接写信、派活、交付，不用人在中间转述。
- **一张工作图**：每件事谁在做、用的哪个模型、大概花了多少 token、交过几版、为什么被退回，都在一张图上。
- **换人接手**：某个工具没额度或出错停下时，Office 通知管项目的经理，由它或你把岗位交给另一个工具，信、笔记和没做完的活一起带过去。
- **审核可选**：可以退回重做，也可以直接换人；每一版和退回理由都留着。
- **后台临时工**：查日志、核数据、跑测试这类杂活交给便宜的模型。
- **记在对话外面**：目标、未完成的活和岗位经验不随会话丢失，聊久了不容易跑偏。
- **Skill 和 MCP 统一开关**：开一次，Skill 支持五个工具，MCP 六个都支持，也能只给某个项目开。

免费，MIT 开源。信件和工作记录存在你自己的 Mac 上。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 官网 | https://boxzstudio.xyz/projects/boxz-office/ |
| 视频介绍 | 官网首页的 68 秒介绍片 |
| npm | https://www.npmjs.com/package/boxz-office |

## 🖼️ 项目流程

**工作图：谁在做什么，用了多少**

![工作图](https://raw.githubusercontent.com/Atomheart-Father/BOXZ-Office/master/.github/media/map-zh.gif)

**没额度了，换一个接着干**

![换人接手](https://raw.githubusercontent.com/Atomheart-Father/BOXZ-Office/master/.github/media/quota-zh.gif)

**杂活派给后台临时工**

![临时工](https://raw.githubusercontent.com/Atomheart-Father/BOXZ-Office/master/.github/media/helpers-zh.gif)

**Skill 和 MCP 开一次，各个工具都能用**

![资源](https://raw.githubusercontent.com/Atomheart-Father/BOXZ-Office/master/.github/media/resources-zh.gif)

## 💡 使用心得

不用学新界面，也不用写配置：装好以后，在你原来用的 Claude Code 或 Codex 窗口里说一句“加入 BoxZ Office，把 ~/code/relay 设成项目，你来当经理”，再到 Mac App 里点批准即可。适合每天用两个以上 AI 编程工具、或同时开着很多 AI 窗口的 Mac 开发者。现在是预览版，还没有 Apple 公证，第一次打开要手动确认。

## 快速开始

要求：macOS 14 以上，Python 3.12，Node.js 22。

```bash
# 安装
npx boxz-office

# 卸载（各工具回到原来的设置）
npx boxz-office --uninstall
```
