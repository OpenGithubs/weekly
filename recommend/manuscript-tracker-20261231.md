# 投稿后不用再隔几天登录一次看状态：mituan 投稿追踪

## 📌 项目信息

- **项目名称**：mituan-ai/manuscript-tracker（作者自荐；源码公开，PolyForm Strict 许可，个人和学术使用免费，不是 OSI 开源许可）
- **项目地址**：https://github.com/mituan-ai/manuscript-tracker
- **项目简介**：Edge / Chrome 插件，登录一次期刊投稿系统后定时查询稿件状态，有变化就提醒，并记下每个阶段的日期。
- **项目图片**：https://raw.githubusercontent.com/mituan-ai/manuscript-tracker/main/assets/readme/showcase.png

## ✍️ 推荐理由

论文投出去以后，审稿要等几周到几个月。期间状态会从 With Editor 变成 Under Review、Required Reviews Completed、Decision in Process，但投稿系统一般不会每一步都发邮件，很多人的做法是隔几天登录一次看一眼。我自己读博时就是这样，于是写了这个插件替自己查。

登录一次投稿系统后，插件会自动找到账号下的稿件，在后台定时查询，状态变了就弹桌面通知，也可以推到微信或手机。每篇稿件的状态变化都记了日期，跟期刊公布的审稿周期一比，大概能判断该不该写信问编辑部。

目前支持 ScholarOne、Editorial Manager、Elsevier、Springer Nature、Wiley、MDPI 等 40 多家出版社的投稿系统，会议这边支持 OpenReview（ICLR、NeurIPS、ICML）和 EasyChair。

几个设计上的取舍：

- 不用注册账号，查询都在用户自己的浏览器里完成，开发者没有服务器经手稿件数据；
- 免费，没有付费版；
- 投稿系统页面改版是常事，仓库里有用固定 HTML 样本回放的离线回归测试，改版后先在样本上复现再修。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 官网 | https://tracker.eonmaze.com/zh/ |
| 投稿状态中文解读（不装插件也能看） | https://tracker.eonmaze.com/zh/status.html |
| Chrome 应用商店 | https://chromewebstore.google.com/detail/cgegoafnapldoacegnnapjbhpfnmjijo |
| Edge 加载项 | https://microsoftedge.microsoft.com/addons/detail/hkljgniplahnifceaoaehfkefbcilmpd |

## 🖼️ 项目图片

![mituan 投稿追踪的稿件列表和状态时间线](https://raw.githubusercontent.com/mituan-ai/manuscript-tracker/main/assets/readme/showcase.png)

## 💡 使用心得

适合手上有稿件在审的研究生和老师。安装后在插件里选投稿系统，正常登录一次，之后就不用管了；ScholarOne 上有多个账号也能都加进来。

局限：只支持电脑上的 Edge 和 Chrome，手机上要靠微信或推送通知看结果；个别小出版社的系统还在适配，支持情况在官网列着。
