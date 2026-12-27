# 开源项目推荐｜Superstorm Subtitle，双语字幕里单独取出口播稿

## 📌 项目信息

- **项目名称**　superstorm-subtitle
- **项目地址**　[huanghe0932-rgb/superstorm-subtitle](https://github.com/huanghe0932-rgb/superstorm-subtitle)
- **项目简介**　从 SRT 或 LRC 提取文稿，按行拆分双语字幕，也可以合并对齐的两条字幕。网页在浏览器本地处理，免登录。

## ✍️ 推荐理由

剪完一条双语视频，校对要一份中文稿，海外同事要一份带时间码的英文字幕。用查找替换删时间码很快，但容易把只有一行的对白、片中数字一起删掉。

在 Superstorm Subtitle 里打开一份上中文、下英文的 SRT，先选「只取上行」导出 TXT，再选「只取下行」导出 SRT。遇到单行或超过两行的段落，工具会保留原文并提示检查。打开网页就能用 11 秒的示例试一遍。

我是项目维护者，使用 Codex 辅助开发和测试。代码采用 MIT 许可。

## 🔗 相关链接

| 类型 | 链接 |
|---|---|
| 网页试用 | [字幕转文稿](https://huanghe0932-rgb.github.io/superstorm-subtitle/transcript.html) · [双语字幕合并](https://huanghe0932-rgb.github.io/superstorm-subtitle/) |
| 输入与输出 | [中英双语 SRT](https://github.com/huanghe0932-rgb/superstorm-subtitle/blob/main/examples/harbor.dual.srt) · [提取的中文 TXT](https://github.com/huanghe0932-rgb/superstorm-subtitle/blob/main/examples/harbor.zh.txt) |
| 离线使用 | [离线网页与 Windows 版](https://github.com/huanghe0932-rgb/superstorm-subtitle/releases/latest) |

## 🖼️ 项目图片

![左边是带时间码的双语原稿，右边是提取出的中文三句话](https://huanghe0932-rgb.github.io/superstorm-subtitle/transcript-preview.png)

## 💡 使用心得

我用示例逐行核对了网页和命令行导出的 6 份文件，三种取行方式分别导出 TXT 和 SRT，内容一致。取行只看位置，如果中途改变了语言顺序，要人工核对。提取模式保留原时间和重叠，对话有意重叠时可以用这个模式。

## 接入或使用示例

在项目目录用 Python 3.11 运行下面两条命令，无需安装第三方包。输出文件名要选新的。

```sh
python superstorm_subtitle.py examples/harbor.dual.srt --extract first -o chinese.txt
python superstorm_subtitle.py examples/harbor.dual.srt --extract last -o english.srt
```
