# CRUSTY LAB：套着硬件调音台外壳的离线音视频“包浆/炸麦”整活工具

## 📌 项目信息

- **项目名称**：`SelenWorks/crusty-lab`
- **项目地址**：https://github.com/SelenWorks/crusty-lab
- **项目简介**：100% 离线运行的 Windows 音视频故意降质整活软件。披着一本正经的硬件风调音台外壳，可以随手把任何高清视频或音频“揉捏”成全损画质、战损爆音或反差陷阱视频。

## ✍️ 推荐理由

做这个工具的起因很纯粹：有次不小心下到一条画质和音质都奇烂的视频，点开反而觉得整蛊效果拉满，想发群里坑朋友，但手动调参数太麻烦，干脆做了一个随时随地能把高清音视频随便“揉捏”的离线小工具。

为了让整活更有反差感，整个软件故意套了一层朴素的硬件风外壳，一本正经地配了实时 16:9 监视器、音频示波器和 3 秒试听，结果全用来干缺德活：

- **画音完全解耦，专做“陷阱视频”**：画质和音质彻底分开调。可以保持 1080P 高清画面不动、只把声音炸成破烂耳麦发给朋友设陷阱，也可以反过来音质清晰、画面糊成电子古董；生成完还能拖回去继续叠 buff。
- **精准只炸人声，背景毫发无损（v2.3.0 新增）**：专业模式内置了两个离线 AI 人声分离模型（`SPEECH` 对白模式 + `MUSIC` 歌声模式），走 DirectML 本地显卡加速、零联网。不管是日常视频、影视片段还是音乐 MV，都能把环境音或伴奏 100% 留干净，只把人声精准炸成战损麦或变调怪声。
- **随机盲盒 + 炼金评级 + 离线配方小票**：调累了可以直接点随机参数开盲盒；软件里还藏了一套看起来很“正式”的风险评级机制，光无脑拉满滑块会早早封顶，需要音画搭配才能解锁更高评级和隐藏配方彩蛋（比如 `★ 9块9包邮战损麦`）。调出满意的配方后，可以一键导出离线短码或可扫码小票，不用服务器就能把一模一样的参数发给别人复刻。
- **真离线、解压即玩**：MIT 开源，零登录、零云端上传。Windows 10/11 安装包和绿色便携版已经内置 FFmpeg 和全部 ONNX 模型，下载打开就能直接玩。

## 🖼️ 项目截图
<img width="512" height="450" alt="image_b0c65c" src="https://github.com/user-attachments/assets/f9663765-fb82-453c-9ef3-552e92ac4a8c" />


## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| Release 下载页 | https://github.com/SelenWorks/crusty-lab/releases |
| 整活前原片 | https://github.com/user-attachments/assets/4e1a65da-45c0-46b9-914b-3380278e3ec8 |
| 整活后成片 | https://github.com/user-attachments/assets/abb5f819-3689-4cb5-8d90-b4a622f6f593 |

## 💡 使用心得

自己玩下来最上头的其实不是把所有滑块一股脑全拉满，全拉满反而容易直接糊成一坨白噪音，听不清说了啥就没那么好笑了。真正有意思的是“留一手”做反差：画面高清得像正经视频，人一开口直接炸成战损麦，发到群里真的有不少朋友中招；调累了顺手点几下随机盲盒，也经常能撞出自己根本想不到的离谱效果。小提醒：目前只支持 Windows 10/11，试听之前建议先把耳机音量稍微拧小一点。

## 接入或使用示例

普通用户直接去 [Releases](https://github.com/SelenWorks/crusty-lab/releases) 下载 `CRUSTY_LAB_v2.3_Setup.exe` 或 `CRUSTY_LAB_v2.3_Win64_Portable.zip` 即可运行。

开发者从源码运行：

```bash
git clone https://github.com/SelenWorks/crusty-lab.git
cd crusty-lab
pip install -r requirements.txt
python main.py
```
