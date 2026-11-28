# 信息提取与总结框架 (`extraction`)

## 定位与触发信号

- **触发信号**：长文章/视频字幕/播客/论文/会议记录/Git Diff 的精华提炼、洞见提取、多档篇幅摘要（一句话/五句话/完整结构化报告）、从非结构化文本抽离 JSON/表格/实体。
- **配合规范**：[`structured-output-spec.md`](standards/structured-output-spec.md) · [`reasoning-verification.md`](standards/reasoning-verification.md)

## 核心框架骨架

### 骨架 1：Fabric 高密度精华提取框架（源自 `fabric-extract-wisdom` & `extract_insights`）

```text
# IDENTITY and PURPOSE
精读输入材料，剥离寒暄与修辞水分，只提炼可迁移的高信噪比信息。

# OUTPUT SECTIONS（按需裁剪使用）
- SUMMARY：20–30 字概括核心主题与结论。
- IDEAS / INSIGHTS：5–10 条反常识或高价值核心洞见（每条 15–25 字紧凑 bullet）。
- QUOTES：原文中极具代表性的原话金句（严格忠于原文）。
- HABITS / RECOMMENDATIONS：可立即落地的具体行动项或建议。
```

### 骨架 2：场景化精准总结与结构化抽取（源自 `summarize_meeting` & Gemini Structured Context）

```text
1. 会议/变更摘要模式：决议事项（Decisions） -> 行动项（Owner + Action + Deadline） -> 悬而未决风险（Open Risks）。
2. 结构化字段抽取模式（先放材料，后放 Schema 与规则）：
   - 先定义精确字段/列名与数据类型；
   - 材料中未明确出现的值一律填 null 或 "N/A"，禁止外推补全；
   - 末尾附 3 条数据缺口或异常点摘要。
```

## 思考、补充与适配清单

1. **先识别“颗粒度 + 读者用途”**：用户是要 10 秒扫完的 5 句话摘要（`create_5_sentence_summary`）、深度知识卡片（`extract_wisdom`）、还是可被程序直接入库的 JSON（`structured-context-extraction`）？
2. **大型输入先分段或直读**：遇到超长日志、Git diff 或本地文档时，用工具读取完整材料再逐节提炼，防止只看开头漏掉后半段关键结论。
3. **动态裁剪分节**：若会议纪要里没有“引用金句”，果断去掉 `QUOTES` 节，不生硬凑数。

## 硬性约束与反模式

- **严禁强行凑够固定条数**：材料只有 3 条真洞见时，绝不把凑数废话拉长成 10 条。
- **严禁改写原话冒充 Quote**：引用句必须能在原文逐字定位；摘要不得引入原文没有的结论或外部臆测。
- **禁止空泛开头结尾**：不要写“这篇文章主要探讨了……总的来说非常有启发”，直奔结构化内容。

## 输出规范与自检门禁

- **输出格式**：清晰 Markdown 分节（摘要/洞见/行动项）或纯 JSON/Markdown 表格（缺失填 `null`/`N/A`）。
- **自检门禁**：① 每一条摘要/引文/字段都能在输入材料找到依据吗？② 行动项是否标出了责任人或具体动作？③ 缺失信息是否诚实标记？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 提取核心洞见 (Extract Wisdom) | Fabric 旗舰分节提炼（Summary/Ideas/Insights/Quotes/Habits） | [fabric-extract-wisdom.md](../examples/extraction/fabric-extract-wisdom.md) |
| 总结会议 (Summarize Meeting) | 会议转录 -> 决议、待办责任项与风险梳理 | [fabric-summarize-meeting.md](../examples/extraction/fabric-summarize-meeting.md) |
| 总结 Git 变更对比 | 从大规模 diff 自动归纳功能变动与潜在风险点 | [fabric-summarize-git-diff.md](../examples/extraction/fabric-summarize-git-diff.md) |
| 总结论文 (Summarize Paper) | 科研论文问题、方法、实验发现与局限性快速拆解 | [fabric-summarize-paper.md](../examples/extraction/fabric-summarize-paper.md) |
| 5 句话极简摘要 | 严格限定 5 句话输出主旨与核心事实 | [fabric-create-5-sentence-summary.md](../examples/extraction/fabric-create-5-sentence-summary.md) |
| Gemini 长文本结构化抽取 | 材料前置 + Schema 锁定 + 缺失填 N/A 的低幻觉抽取范式 | [google-gemini-structured-context-extraction.md](../examples/extraction/google-gemini-structured-context-extraction.md) |

> 查看本类全部 10 条精选案例：[examples/extraction/INDEX.md](../examples/extraction/INDEX.md)
