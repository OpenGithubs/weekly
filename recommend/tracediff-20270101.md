# 从耗时回退追到上游字段：TraceDiff

## 项目信息

- **项目名称**：windsup516/TraceDiff
- **项目地址**：https://github.com/windsup516/TraceDiff
- **项目简介**：本地对比两次程序运行，查看执行路径、字段级输入输出、分步耗时，以及哪些 Python 改动行在这次运行中没有命中。
- **项目图片**：https://windsup516.github.io/TraceDiff/field/trace.png

## 推荐理由

升级一个依赖后，1,014 份文档生成的 HTML 逐页相同，64 条查询的排序也没变。为什么更新索引并执行这批查询的中位耗时从 167 ms 涨到 362 ms？

我是 TraceDiff 的作者。我用公开的 FastAPI 文档搭了一套本地增量检索实验。最慢的环节是分词，但它收到的任务量从零变成了 9,957 节。沿依赖关系往上看，最早出现「记录的输入一致，输出不同」的节点是目录元数据。Python-Markdown 多返回了两个字段，恰好都进了应用的缓存键。

对照实验里，单独去掉任一字段都没有用。只保留索引实际使用的标题字段，同时保留章节标识和正文，才将重建范围缩小到 4 节，中位耗时回到 170 ms。相反，只按章节 ID 复用看似更快，换一批文档就留下 391 条过期记录，64 条查询中有 13 条的排序发生偏差。

## 相关链接

| 类型 | 链接 |
|---|---|
| 交互实验 | [切换缓存键，查看失效范围](https://windsup516.github.io/TraceDiff/field/) |
| 反例 | [换一批文档，核对错误复用的结果](https://windsup516.github.io/TraceDiff/field/#view=gate&lang=zh&corpus=update&policy=id-only) |
| 原版看板 | [浏览器内对比两份 JSONL](https://windsup516.github.io/TraceDiff/?lang=zh) |
| 排查笔记 | [从新增字段到改动行命中，附复算代码](https://github.com/windsup516/TraceDiff/blob/main/docs/index-regression.md) |
| 实现讨论 | [两个无环图合并后有环，怎么展示历史连线？](https://github.com/xyflow/xyflow/discussions/6278) |

## 项目图片

![实测导览中的目录元数据、缓存键、失效计划与分词](https://windsup516.github.io/TraceDiff/field/trace.png)

## 使用心得

比起只记录各函数的耗时，我更建议在步骤交界处再记一个数：命中缓存的条数、读入的分片数，或者工具调用次数。这样才能判断一次任务变慢了，还是下游突然多做了很多次。

这是独立实验，不是上游生产故障。每种策略热缓存运行 60 轮，统计批次耗时，包含 SDK 采集，不含文档加载和渲染。导览是为本案例制作的讲解页，复现包里另有原版 v0.4.0 看板。项目及文稿有 AI 辅助。

## 接入或使用示例

[下载离线复现包](https://github.com/windsup516/TraceDiff/releases/download/v0.4.0/TraceDiff-0.4.0-field-kit.zip)。解压后在含有 replay 目录的文件夹执行（Python 3.10+）：

```bash
python3 -I -B replay/verify.py
```

脚本同时核验预期失败和预期通过：两个文档快照上，只按 ID 复用通过 153/178 个业务检查，修正方案通过 178/178 个。验证自己的程序时，任意语言可先对比整条命令的执行，细看非 Python 程序的内部步骤则需要程序上报或导入 OTLP。项目采用 MIT 许可，Python 命令行没有第三方运行时依赖。
