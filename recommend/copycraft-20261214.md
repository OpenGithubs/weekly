# 项目短标题:CopyCraft 字帖工坊，24 种可打印字帖在本地生成

## 📌 项目信息

- **项目名称**：CopyCraft
- **项目地址**：https://github.com/niyongsheng/CopyCraft
- **项目简介**：面向小朋友练字、学校教学与家庭练习的开源字帖生成器。输入姓名、生字、拼音、单词或数学题，选好字体与格子，就能导出可直接打印的 A4 字帖，支持 Web / macOS / Windows / Linux。
- **项目图片**：https://github.com/user-attachments/assets/9242b247-f713-4985-9f77-98c886632750

## ✍️ 推荐理由

给孩子布置练字，最麻烦的往往不是写，而是找字帖：买来的字帖内容固定，网上下的 PDF 改不了姓名和生字；自己用 Word 画田字格、拼音四线三格、竖式对齐，排版一下午，打印出来还常常对不齐。

CopyCraft 把这件事做成「填内容 → 选样式 → 导出 A4」三步：

1. **24 种字帖**：姓名、汉字、生字组词、看拼音写词语、古诗词、段落、拼音字母、笔画、控笔、英语单词、数字、加减法、竖式计算、脱式计算、珠心算、空白练习纸、学习时钟与笔顺查询，基本覆盖小学低年级到家庭的常见练习。
2. **完整定制**：字体、字号、行距、边距、八种格子、颜色和标题都能调，设置会自动记住；同一个字帖换一批生字就能复用。
3. **模板库与练习册**：内置课本同步、结构规律、偏旁部首、生字组词等模板，支持 `?preset=` 分享链接；练习册模式可以把「结构 → 生字 → 组词 → 段落」等多张字帖合成一本，一次导出全部页面。
4. **笔顺示范**：姓名和笔顺查询可以逐笔推进，支持不重复生成与一字一行，适合刚开始学写字的小朋友。
5. **双格式导出**：PDF 直接打印，Word 则把高清 A4 页面图嵌入文档，方便老师二次排版。
6. **本地生成**：输入的字词、姓名和段落都在浏览器或本机 Electron 进程中生成、预览和导出，不上传服务器；匿名统计可在「设置 → 隐私」中关闭。

项目使用 React + TypeScript + Vite 构建界面，Electron 打包桌面端，PDF / Word 导出分别由 jsPDF 和 docx 完成，采用 MIT 协议。Web 版打开即用，桌面端提供 macOS / Windows / Linux 安装包。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线体验 | https://copycraft.looplooptech.com/ |
| 源码仓库 | https://github.com/niyongsheng/CopyCraft |
| 下载安装包 | https://github.com/niyongsheng/CopyCraft/releases |
| 隐私说明 | https://github.com/niyongsheng/CopyCraft/blob/main/PRIVACY.md |

## 🖼️ 项目图片

![CopyCraft 字帖生成界面](https://github.com/user-attachments/assets/9242b247-f713-4985-9f77-98c886632750)

## 💡 使用心得

作者自荐。我家孩子上小学，老师每周会布置生字抄写。以前我是在网上找字帖模板再改字，现在直接打开 CopyCraft，输入本周生字、选「生字组词」或「看拼音写词语」，导出 PDF 就能打印。桌面版会记住上次的字体、格子、页边距，换字不用重新调一遍；出门在外用网页版也能直接打印。比较实用的细节是笔顺演示和竖式、脱式这类数学练习，省去了自己对齐格子的时间。

## 接入或使用示例

网页版直接访问 https://copycraft.looplooptech.com/ 使用；本地开发或自行部署：

```bash
npm install
npm run dev          # Web: http://localhost:5178
npm run dev:desktop  # Electron + Vite HMR
npm run build:web    # 静态站点，输出 dist/
```

模板分享链接只包含模板 ID，例如 `?preset=<模板 ID>`，打开后会自动套用对应的字帖内容和版式。
