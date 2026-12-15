# 让编程助手直接读 YouTube 字幕：youtube-transcript-skills

## 📌 项目信息

- **项目名称**　tubeagentkit/youtube-transcript-skills（维护者自荐）
- **项目地址**　https://github.com/tubeagentkit/youtube-transcript-skills
- **项目简介**　一个 Agent Skill。装好后，Claude Code、Cursor、Codex、OpenCode 等编程助手可以直接读取 YouTube 视频字幕，搜索视频，浏览频道的上传、Shorts、直播和播放列表。

## ✍️ 推荐理由

看技术视频时常想问一句「这段讲到哪了」，或者让助手把一小时的课整理成笔记。助手自己打不开 YouTube，复制字幕又要换好几个网页。

这个 Skill 把这些步骤交给助手。在对话里贴一个视频链接，说「总结一下」或「哪里讲到了定价，给我时间点」，助手会先取字幕，再回答，并附上可以直接跳转的时间点。除了字幕，它还能搜索 YouTube、在某个频道里搜索、列出频道最近的视频和播放列表、读取视频详情和评论。

项目采用 MIT 许可证，安装只需一行命令。第一次使用时，助手会引导你用邮箱申请 API key，不需要打开网页后台。字幕通过 getyoutubetranscript.com 的 API 获取，按请求计费，套餐见[价格页](https://getyoutubetranscript.com/pricing)。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 安装说明 | [README](https://github.com/tubeagentkit/youtube-transcript-skills#install) |
| Skill 文件 | [SKILL.md](https://github.com/tubeagentkit/youtube-transcript-skills/blob/main/skills/youtube-transcript/SKILL.md) |
| skills.sh | [tubeagentkit/youtube-transcript-skills](https://skills.sh/tubeagentkit/youtube-transcript-skills) |

## 💡 使用心得

安装：

```bash
npx skills add tubeagentkit/youtube-transcript-skills --skill youtube-transcript
```

我拿 Google 的 3 分钟视频《How Search Works》试了带时间点的中文翻译（`timestamps=true`、`translate=zh-CN`）。返回的是英文原字幕的中文机器翻译，每行保留原来的时间点，共 33 行。PageRank 出现在 [1:30] 那一行，所以问「哪里讲到了 PageRank」时，助手可以直接给出这个时间点。

需要注意两点。翻译行沿用原字幕的断句，一句话有时会被拆在两个时间点上，适合查找和做笔记，直接当成稿要再整理一遍。视频没有字幕时默认会报错，不会编造内容；需要的话可以让助手改用从音频生成文字稿的模式，这种模式按视频时长计费。
