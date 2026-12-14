# 发票合合 InvoiceMerge：纯浏览器零上传完成电子发票 A4 拼版与报销台账

## 📌 项目信息

- **项目名称**：Dreamt-Deer-Waking-Fish/invoice-merge（发票合合，作者自荐）
- **项目地址**：https://github.com/Dreamt-Deer-Waking-Fish/invoice-merge
- **项目简介**：100% 纯浏览器本地运行的电子发票 A4 二合一/四合一拼版打印与台账提取工具，自动解析 PDF 发票号码、开票日期、价税合计并生成人民币大写，全程零上传。
- **项目图片**：https://raw.githubusercontent.com/Dreamt-Deer-Waking-Fish/invoice-merge/main/cover.jpg

## ✍️ 推荐理由

年底集中报销时，几十张滴滴、高铁、餐饮和采购电子发票 PDF 逐张打印既费纸又难核对总额；把含税号、金额、公司抬头的财务原件上传给在线 PDF 合并网站，又存在明显的隐私与合规风险。

发票合合（InvoiceMerge）采用 MIT 协议开源，将 `pdf-lib` 与 `pdf.js` 完全运行在浏览器本地内存中，断网环境下也能使用：

1. **坐标流字段解析**：不依赖服务端 OCR，直接在客户端按 PDF 文本坐标流识别发票号码、开票日期、销售方与价税合计，自动拦截重复发票；
2. **标准 A4 拼版与裁剪线**：支持每页 2 张或 4 张智能缩放居中排版，自动绘制虚线裁剪参考线与页眉统计，一次导出可打印 PDF；
3. **自动生成报销台账**：实时汇总含税总金额与财务规范人民币大写，支持一键导出 UTF-8 BOM CSV，Excel 双击打开不乱码。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线体验 | [内置演示发票，打开即用](https://dreamt-deer-waking-fish.github.io/invoice-merge/) |
| 开源仓库 | [GitHub (MIT License)](https://github.com/Dreamt-Deer-Waking-Fish/invoice-merge) |
| 技术拆解 | [Dev.to：零上传纯浏览器 PDF/CSV 工具避坑实录](https://dev.to/novadevworks/building-air-gapped-local-first-web-tools-fixing-gbk-csv-encoding-offline-pdf-workers-and-1l44) |

## 🖼️ 项目图片

![发票合合 InvoiceMerge 纯本地电子发票 A4 拼版与台账预览](https://raw.githubusercontent.com/Dreamt-Deer-Waking-Fish/invoice-merge/main/cover.jpg)

## 💡 使用心得

打开在线页后，可直接点“一键加载演示发票”测试 A4 二合一/四合一拼版与重复号码去重；实际报销时直接全选本机多张电子发票 PDF 拖入页面即可。纯内网财务机建议搭配桌面 Chrome/Edge 使用，确保 PDF 渲染字体清晰。
