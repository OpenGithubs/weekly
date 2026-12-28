# KanaPanel：让看不清小字的人也能读日文漫画

## 📌 项目信息

- **项目名称**：elgansayer/KanaPanel
- **项目地址**：https://github.com/elgansayer/KanaPanel
- **项目简介**：为低视力读者和日语学习者做的日文漫画阅读器。AI 找出每一格并识别文字，对白用大字写在画面下方。
- **项目图片**：https://raw.githubusercontent.com/elgansayer/KanaPanel/main/site/share.png

## ✍️ 推荐理由

我是作者，有视力障碍。漫画里的字对我来说太小，放大以后，每看一个对话框都要来回拖动页面，所以为自己的日常阅读做了这个项目。也许对其他看不清小字的人也有用。

- **字变成真正的文字**：可以调整字号、间距和颜色，也可以朗读，不用拖动页面。
- **适合学日语**：对白以分词的假名显示，可以打开汉字、罗马字和英文翻译；点词查词义，生词可以导出到 Anki。
- **一套代码，两个平台**：网站和安卓版都用 React，安卓版用 Capacitor 打包。自动测试会在 200% 系统字号下运行真正的安卓应用，检查页面是否放得下。

使用前请了解：

- 网站需要用 Google 账号登录，限 18 岁以上。界面和翻译目前只有英文。
- 不附带漫画，请使用你有权使用的文件。
- 上传的漫画默认会分享给其他已登录的读者；取消勾选“Share with other readers”就不会分享。
- AI 会出错；不描述画面内容；还没有用读屏软件认真测试过。
- 代码开源（AGPL-3.0）。在网站上阅读免费，每个账号可免费转换一次，之后用自己的 Gemini 密钥或购买次数包。
- 安卓版还在 Google Play 封闭测试，没有公开发布。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 网站 | https://kanapanel.com/ |
| 试用文件（我们自己画的两页漫画） | https://github.com/elgansayer/KanaPanel/blob/main/examples/rainy-day-cat.pdf |

## 🖼️ 项目图片

![黄色背景。左边写着 KanaPanel, Japanese comics, large enough to read。右边是一格漫画，小猫在雨中说“にゃあ”，这句话用大号黄字写在漫画下方。](https://raw.githubusercontent.com/elgansayer/KanaPanel/main/site/share.png)

中文由 AI 助手 Claude 撰写。
