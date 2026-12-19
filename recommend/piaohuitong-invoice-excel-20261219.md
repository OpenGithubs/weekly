# 票汇通：纯本地零上传解析 PDF/OFD/XML 数电发票并汇总 Excel

## 📌 项目信息

- **项目名称**：ylty1516/piaohuitong-invoice-excel
- **项目地址**：https://github.com/ylty1516/piaohuitong-invoice-excel
- **项目简介**：100% 纯本地零上传解析国内增值税 PDF、数电 PDF、OFD 与 XML 发票，一键导出带公式 3 表 Excel 报销汇总、重复发票标红、批量规范重命名与 A4 二合一/四合一打印拼版。
- **项目图片**：https://raw.githubusercontent.com/ylty1516/piaohuitong-invoice-excel/main/assets/cover-invoice.png

## ✍️ 推荐理由

我是票汇通（PiaoHuiTong）的开发者。每年年底报销与财务归档时，手头的电子发票往往混杂着增值税 PDF、全电/数电 PDF、数电 `<EInvoice>` XML 以及国产版式 OFD 四种格式。手工抄录进 Excel 既耗时又易错，而将包含企业税号和交易流水的涉税发票上传到第三方在线识别网站又存在明显的隐私泄密顾虑。

**票汇通**将全部解析与导出逻辑留在本地完成（浏览器 Web 版打包 `PDF.js` / `JSZip` / `pdf-lib`，零外部 CDN、零字节上传；对 OFD 直接本地三层解包读取结构化 XML，无需云端 OCR 即可零误差提取 15 项标准字段）。除了生成带真实 `=SUM()` / `=SUMIF()` 公式的 3 工作表报销 Excel 外，还内置了重复发票查重标红、按 `{日期}_{销售方}_{价税合计}元_{发票号}` 批量规范重命名，以及报销贴单刚需的 A4 二合一/四合一打印拼版 PDF。

项目 Web Core 与 Python CLI 均采用 MIT 许可证开源，仓库自带 8 份合成的中国电子发票夹具与完整自动化测试；在线演示免登录且提供“一键加载演示发票”按钮，可零门槛实测全流程。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/ylty1516/piaohuitong-invoice-excel#readme |
| 演示地址 | https://jungal.live/invoice/ |
| 其他仓库 | https://github.com/ylty1516/xingyao-lottery-3d / https://github.com/ylty1516/local-office-toolbox |

## 🖼️ 项目图片

![票汇通封面](https://raw.githubusercontent.com/ylty1516/piaohuitong-invoice-excel/main/assets/cover-invoice.png)

![批量解析与重复标红](https://raw.githubusercontent.com/ylty1516/piaohuitong-invoice-excel/main/assets/ui-parsed-demo.png)

## 💡 使用心得

- **真正零上传**：拔掉网线也能在浏览器本地或本机 Python CLI 完整跑通 PDF/OFD/XML 解析与导出，适合企业财务和敏感报销场景。
- **开箱即测**：页面内置 5 份合成演示发票（含重复发票样例），不用准备自己的真发票也能在 3 秒内验证提取精度和查重标红效果。
- **开源透明**：核心源码 MIT 开源，另为不懂命令行的办公人员提供可选的 Windows 单文件双击离线专业版。

## 接入或使用示例

```bash
git clone https://github.com/ylty1516/piaohuitong-invoice-excel.git
cd piaohuitong-invoice-excel
pip install -r requirements.txt

# 批量解析文件夹内 PDF / OFD / XML 发票，导出 Excel、规范重命名并生成 A4 二合一打印 PDF
python cli/invoice_cli.py ./fixtures \
  --excel ./报销汇总表.xlsx \
  --rename-dir ./已规范重命名 \
  --a4 ./A4二合一打印.pdf --layout 2
```
