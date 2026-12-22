# 同一处伏笔，两份试稿 | Magua 麻瓜

## 📌 项目信息

- **项目名称**　DrizzleGig/magua-desktop
- **项目地址**　https://github.com/DrizzleGig/magua-desktop
- **项目简介**　开源的桌面小说创作 Agent。作者可以选段讨论剧情、对照试稿、采纳或撤销改写，也可以在独立的同人分支里改编故事。
- **项目图片**　https://github.com/DrizzleGig/magua-desktop/raw/16427abe05e5a95125d93b58e9b636712103e094/assets/magua-zh.gif

## ✍️ 推荐理由

写长篇时，人物一个小动作就可能改变整场戏。十年后师徒重逢，师父把剑换到了左手。第三章写过，这个动作代表他还想教徒弟一招。徒弟如果收剑，说“您教下一位吧”，这场戏像一场告别。如果他也换到左手，请师父先出招，师徒的位置就倒了过来。

Magua 把试稿和正文分开保存。两种写法可以先放在一起比，作者读过、改过，再决定留下哪一份。写作核心还会检查试稿对应的章节版本，避免旧提案覆盖后来改过的正文。

项目使用 TypeScript 和 Electron，按 MIT 许可开源。我是项目维护者，推荐给写长篇、做同人创作的作者，以及在做 AI 编辑器的开发者。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 项目说明 | [中文 README](https://github.com/DrizzleGig/magua-desktop/blob/main/README.zh.md) |
| 演示地址 | [师徒重逢 · 两种走向](https://maguanovel.com/) |
| 视频介绍 | [48 秒看完选稿和撤销](https://www.bilibili.com/video/BV1ptSAzsE8z/) |
| 技术实测 | [撤销后正文一字没变，为什么旧的 AI 试稿还是不能直接采纳？](https://juejin.cn/post/7721604285277077538) |
| 桌面版 | [Windows x64 下载与校验](https://github.com/DrizzleGig/magua-desktop/releases/tag/v1.0.1) |

## 🖼️ 项目图片

![对照徒弟收剑和换手的两种写法](https://github.com/DrizzleGig/magua-desktop/raw/16427abe05e5a95125d93b58e9b636712103e094/assets/magua-zh.gif)

## 💡 使用心得

用 v1.0.1 的写作核心做测试时，我基于同一版正文准备了两份试稿。采纳第一份再撤销，正文逐字恢复，版本号却从 2 变成了 4。第二份仍绑定第 2 版，直接采纳会被拒绝。重新核对正文、基于第 4 版创建试稿后，相同的文字才成功写入。

## 接入或使用示例

1. 打开官网，点「体验创作演示」，查第三章的前文。
2. 选一个走向，再点「换个走向」，看看徒弟的态度怎么变了。
3. 试着改写一句，点「采纳这一稿」，再点「撤销采纳」。

网页使用预写片段，不调用模型。Windows x64 桌面版安装包未签名，运行前请核对发布页的 SHA-256。本地手写无需模型。在线协作需要自备模型服务，选段和上下文可能发送给服务商并产生费用。
