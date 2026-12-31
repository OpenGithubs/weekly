# 项目短标题:LEGO Style Video：一句剧情，先在本地排出一条积木定格小样

## 📌 项目信息

- **项目名称**：yuzhang-zhong/lego-style-video
- **项目地址**：https://github.com/yuzhang-zhong/lego-style-video
- **项目简介**：给 Claude Code、Codex 用的 Skill，把一句剧情拆成四个镜头，在本地渲染竖屏积木定格预演。
- **项目图片**：https://raw.githubusercontent.com/yuzhang-zhong/lego-style-video/main/examples/dont-push-cat/assets/dont_push_cat.gif

## ✍️ 推荐理由

我是作者。用视频模型做积木短片，最常见的毛病是人仔到第三个镜头就长出了手指，或者换了一张脸。所以我把人仔的造型先固定下来，发提示词之前再跑一遍检查，看有没有写跑偏的地方。

本地预演不用 API key，装了 Node.js 18 就能出关键帧，再装 ffmpeg 能导出带配乐的 MP4 和 GIF。它只适合看构图、走位和节奏，不是成片；要成片得自己接可灵、即梦这类模型，费用另算。三视图和分镜拼板目前只有 Windows 能合成。

MIT 协议，和乐高集团没有关系，积木和胸徽都是无品牌的设计。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 项目主页 | https://yuzhang-zhong.github.io/lego-style-video/zh/ |
| 中文 README | https://github.com/yuzhang-zhong/lego-style-video/blob/main/README.zh-CN.md |

## 🖼️ 项目图片

![别推橘猫：橘猫和爱心马克杯的竖屏预演](https://raw.githubusercontent.com/yuzhang-zhong/lego-style-video/main/examples/dont-push-cat/assets/dont_push_cat.gif)

## 接入或使用示例

先把 Skill 装进编程助手，再在仓库根目录跑一次本地预演：

```bash
npx skills add https://github.com/yuzhang-zhong/lego-style-video --skill lego-style-video
node scripts/render_preview.mjs --spec templates/custom_story_spec.json --out-dir out/brick-demo --force
```
