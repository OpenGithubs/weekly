# bid-rejection-checklist-kit 政采与工程标书防废标离线核对工具包（作者自荐）

## 📌 项目信息

- **项目名称**：ijuaner/bid-rejection-checklist-kit
- **项目地址**：https://github.com/ijuaner/bid-rejection-checklist-kit
- **项目简介**：作者自荐。政采与工程标书 MIT 开源离线防废标工具包（Node/Python 零依赖），核对报价大小写算术、模板串项、暗标简称与证照有效期。
- **项目图片**：https://bid.newidea.top/images/hero-report-showcase.png

## ✍️ 推荐理由

赶标到封标前夜，很多废标并不是技术方案不够好，而是栽在人工肉眼最容易看漏的硬伤上：开标一览表人民币大小写差一位、分项报价表「单价 × 数量」加总差几分钱、套用上家模板忘改采购人或旧项目编号、暗标正文或文件属性漏出公司简称、建造师证/安许证/社保比开标日早过期一天。

这类标书通常涉密，投标专员和造价人员既不放心把整份标书传给陌生云端服务，也不希望靠“猜”来审核数字。这个工具包坚持纯规则与整数分算术、零外部依赖、零网络请求，完全在本机离线运行：

1. **金额精确到分，杜绝浮点误差**：Node.js（`bin/check-rmb-quote.mjs`）与 Python（`python/check_rmb_quote.py`）双版本统一换算整数分比对，支持千分位、`万元/元` 混算、财务大写形式纠错与 CSV 分项报价表整表验算。
2. **一揽子封标清单与证照截止日核验（v1.1.0）**：`bin/check-bid-checklist.mjs` 自动拦截未打勾的 `【红牌】` 必查项，交叉比对投标函总价、开标一览表、报价大写与分项汇总，并对照开标日期预警过期或 30 天内临期的营业执照、安许证、建造师证、ISO 证书及社保滞后，同步校验工期与质保期前后矛盾（自动换算如 `2 年 = 24 个月`）。
3. **旧模板串项与暗标留痕扫描**：`bin/check-template-placeholders.mjs` 扫描 `XX公司`、`【请填写】`、往年年份、指定禁用旧甲方/旧编号及暗标禁用简称。
4. **即拿即用的 2026 清单与脱敏样本**：内置政采与工程暗标两份 2026 逐条核对清单、6 份完全脱敏的合规/雷区示范样本，以及 Node 13 项 + Python 5 项自动化测试，全部在本地可复现。

如果你手头需要直接拖入 `.docx` / `.xlsx` / `.pdf` 在浏览器里本机自查，也配套做了同源在线入口（免费本机自查不注册、文件留在自己电脑浏览器内处理；另外提供按次付费的 6 模块双文件深度体检，完全按需自选）。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| GitHub 开源仓库（MIT） | [ijuaner/bid-rejection-checklist-kit](https://github.com/ijuaner/bid-rejection-checklist-kit) |
| v1.1.0 发布说明 | [Release v1.1.0](https://github.com/ijuaner/bid-rejection-checklist-kit/releases/tag/v1.1.0) |
| 免费本机自查（免注册，支持 Word/Excel/PDF） | [标检通免费本机自查](https://bid.newidea.top/free-check?utm_source=opengithubs) |
| 2026 政采与工程核对清单 | [checklists/](https://github.com/ijuaner/bid-rejection-checklist-kit/tree/main/checklists) |

## 🖼️ 项目图片

![配套在线版标检通深度体检报告与红灯页码定位样张](https://bid.newidea.top/images/hero-report-showcase.png)

## 💡 使用心得

- 适合政采投标专员、工程造价预算员、信息化售前与中小企业商务团队，在封标前 5 分钟跑一遍脚本或核对清单，把低级算术、串项和证照过期错误提前挡在交标之前。
- 仅用于投标人合法合规的交标前内部自检排雷，不涉及任何违规用途，也不接入外部生成式接口。

## 接入或使用示例

```bash
git clone https://github.com/ijuaner/bid-rejection-checklist-kit.git
cd bid-rejection-checklist-kit

# 1. 核对单笔人民币大小写（支持元/万元，退出码 0 表示通过）
node bin/check-rmb-quote.mjs --amount "1,286,540.50" --upper "壹佰贰拾捌万陆仟伍佰肆拾元伍角整"

# 2. 整表验算分项报价 CSV（脱敏雷区样本返回退出码 1 并定位行号与差额）
node bin/check-rmb-quote.mjs --file samples/gov-quote-rejection-traps.csv

# 3. 联动校验封标清单、多处总价与证照到期日（v1.1.0）
node bin/check-bid-checklist.mjs samples/bid-submission-traps.md --opening-date 2026-12-28

# 4. 无需 Node.js 也可用 Python 标准库离线运行
python3 python/check_rmb_quote.py --file samples/gov-quote-valid.csv

# 5. 运行全套 Node + Python 自动化测试
npm test
```
