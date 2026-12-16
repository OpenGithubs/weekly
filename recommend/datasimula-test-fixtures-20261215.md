# 项目短标题:DataSimula CC0 测试数据集与校验套件

## 📌 项目信息

- **项目名称**：datasimula-test-fixtures
- **项目地址**：https://github.com/aertas77/datasimula-test-fixtures
- **项目简介**：基于 CC0 协议的可复现合成测试数据集与零依赖 Python 校验套件，覆盖 SQL 外键对账、8 开关两两组合 API 测试、JSON Schema 负例校验与时序告警迟滞测试。
- **项目图片**：https://datasimula.com/social-preview.png

## ✍️ 推荐理由

在做 SQL 报表测试、数据管道校验或 API 参数验证时，常见问题是要么不敢上传真实业务表结构，要么手写的随机 Mock 数据每次运行都在变、外键关联容易断裂。

`datasimula-test-fixtures` 汇总了由纯浏览器端 WebAssembly 合成数据工具 **DataSimula**（Pyodide + DuckDB-Wasm，零服务端上传、免注册）生成的 6 组确定性 CC0 基准测试集与纯标准库校验脚本（`verify_fixtures.py`）：

1. **外键通过但金额少算 97.46 的账单对账陷阱**：30 张发票与 90 条明细，演示删除子表记录后 `PRAGMA foreign_key_check` 依然报错为 0，以及如何用控制总数（Control Totals）拦截数据丢失。
2. **Pairwise 两两组合 API 测试**：8 个布尔开关穷举需 256 次请求，用 9 条确定性 JSON 请求即可 100% 覆盖全部 112 种两两组合，并附 Python 脚本定位未覆盖的三元组。
3. **JSON Schema 2020-12 边界与负向测试**：每个负例同时绑定预期失败的 JSON Pointer（如 `/lines/0/quantity`）与关键字（`minimum` / `maximum`），防止负向测试“因错误原因通过”。
4. **时序数据缺失行与告警去重**：包含 SQL `LAG()` 窗口函数检测 24 小时断档与连续慢采样迟滞告警基准数据。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线生成器 | https://datasimula.com/ |
| Fixture Studio (SQL/OpenAPI/DuckDB/Parquet) | https://datasimula.com/fixture-studio/ |
| JSON Schema 负例生成器 | https://datasimula.com/schema-fixtures/ |
| 交互式演示页 | https://aertas77.github.io/datasimula-test-fixtures/ |
| Hugging Face 数据集 | https://huggingface.co/datasets/aertas77/datasimula-invoice-reconciliation |

## 💡 使用心得

克隆仓库后无需安装任何第三方依赖，直接运行 `python3 verify_fixtures.py` 即可在 1 秒内跑完 6 类数据质量与接口契约断言；如果需要自定义 SQL DDL、OpenAPI 3.1 + MSW 2 Mock 或导出 Parquet / DuckDB，可以直接在浏览器打开 `datasimula.com/fixture-studio/` 本地生成。

## 接入或使用示例

```bash
git clone https://github.com/aertas77/datasimula-test-fixtures.git
cd datasimula-test-fixtures
python3 verify_fixtures.py
```
