# uni-app x 蒸汽模式五端 UI 组件库：Mugsun UI

## 📌 项目信息

- 项目名称：mugsun/mugsun-uniappx-ui
- 项目地址：https://github.com/mugsun/mugsun-uniappx-ui
- 项目简介：面向 uni-app x 蒸汽模式和标准 TypeScript 编写的 MIT 开源 UI 组件库，151 个组件覆盖 Android、iOS、鸿蒙、小程序与 Web。
- 项目图片：https://mugsun.com/readme/uniappx-demo.png

## ✍️ 推荐理由

uni-app x 切到蒸汽模式和样式隔离 2.0 之后，不少旧组件库带着历史包袱，在鸿蒙和微信小程序上容易碰到样式串扰、黑闪或者主包超体积。Mugsun UI（ms-ui）干脆按新规范从零重写了一套，一份标准 TypeScript 源码覆盖 Android、iOS、HarmonyOS 6.0+、微信小程序和 Web，当前版本 v1.1.0，全部 MIT 开源。

库里目前有 151 个组件和 9 套常见业务场景页，除了基础表单、导航和弹层，还自带零依赖 2D Canvas 图表、AI 流式对话与思考链组件、388 个离线矢量图标，以及 iOS 26 原生液态玻璃在其余端平滑降级的方案。核心包本身不碰敏感系统权限，相机、图表、网页容器等能力拆进按需扩展包，方便上架过审和控制小程序包体。

用 AI 编程助手写 uni-app x 页面时经常遇到瞎编旧语法的问题，ms-ui 随包附带了紧凑索引 llms-index.json、SKILL.md 和本地体检脚本，可以直接接进 Cursor、Claude Code 或 HBuilderX 里减少幻觉。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | https://mugsun.com/uniappx/ |
| 在线演示 | https://mugsun.com/demo/ |
| 插件市场 | https://ext.dcloud.net.cn/plugin?name=ms-ui |
| 国内镜像 | https://gitee.com/mugsun/mugsun-uniappx-ui |
| 关联后端 | https://github.com/mugsun/mugsun-boot |

## 🖼️ 项目图片

![ms-ui 五端组件演示](https://mugsun.com/readme/uniappx-demo.png)

![暗黑换肤与工作台演示](https://mugsun.com/readme/demo-theme-studio.gif)

![零依赖图表与 AI 思考链演示](https://mugsun.com/readme/demo-chart-ai.gif)

## 💡 使用心得

需要 HBuilderX 5.38 及以上（推荐 5.39+）。初次接入可以直接从 DCloud 插件市场导入 ms-ui，先跑一遍随包的 ms-ui-doctor 体检脚本确认 manifest、theme.json 和小程序组件配置，能绕开大半常见环境坑。想先看交互和暗黑切换效果，手机或浏览器直接点 mugsun.com/demo/ 就能试。

## 接入或使用示例

在 App.uvue 引入 `styles/index.scss` 之后，所有 ms-* 组件都会通过 easycom 自动按需注册，页面外层包一层 `<ms-page title="首页">` 就能默认联动亮暗模式、品牌主题预设和适老化大字，里面直接放 `<ms-button theme="primary">` 等组件就能用。

需要弹窗反馈时调用 `showMsToast` 即可，不用自己维护全局弹窗状态；想看 151 个组件的完整写法和微信小程序组件配置，可以直接跑一遍随包的 `ms-ui-doctor` 脚本打印可复制片段。
