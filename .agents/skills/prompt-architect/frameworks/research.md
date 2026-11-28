# 调研与学术研究框架 (`research`)

## 定位与触发信号

- **触发信号**：多源资料文献综述、技术选型横向对比调研、行业与前沿洞察报告、论文解析与总结、本科/硕士学位论文大纲审核/章节撰写/润色降重/防 AIGC/答辩 PPT 设计。
- **配合规范**：[`reasoning-verification.md`](standards/reasoning-verification.md)（证据分层与防编造引用） · 若需输出答辩图/架构图，叠加 [`data-analysis.md`](data-analysis.md)。

## 核心框架骨架

### 骨架 1：循证多源调研与横向对比框架（源自 `evidence-synthesis` & `fabric-analyze-paper`）

```text
1. 边界界定：明确核心研究问题、时间窗口、允许采信的资料范围（若仅限用户本地材料，则严禁引入外部臆测）。
2. 同维度结构化抽取：按统一表头提取各对象/论文的「研究对象、核心方法、关键实验指标、前置假设、局限性」。
3. 四层证据区分：
   - Observation（客观观测与原数据）
   - Interpretation（作者/智能体分析阐释）
   - Disagreement（多方结论冲突处）
   - Evidence Gap（缺失依据或无法验证的空白）
4. 可定位引用：每条核心论断附带可追溯的文献编号、链接或原文定位；缺据直接写“证据不足”。
```

### 骨架 2：学位论文“先做后写、分章规范”流水线（源自 `paper-write-prompt`）

```text
核心原则：先夯实方法与实验章节，再回写绪论与摘要，确保综述和结论言之有物。
1. 大纲审核：区分理工科（问题->方法->实验对比->消融）与文科（理论框架->现状实证->对策建议），核查逻辑闭环。
2. 结构仿写：只学习范文的段落逻辑、学术语气与过渡方式，严禁复用范文事实与实验数据。
3. 学术润色与防 AIGC：去空洞套话、消除机械对称排比，统一术语、标点与图表引用编号。
```

## 思考、补充与适配清单

1. **严格划定“信息源边界”**：强智能体若同时有本地文档与联网检索能力，必须先看清用户是要“只基于本地资料汇总”还是“联网核查最新进展”，并在报告开头注明资料截止日期与来源范围。
2. **明确比较维度**：不要只堆砌各家介绍，主动构造横纵对比表（适用边界、成本/性能、优缺点、推荐结论）。
3. **理工 vs 文科差异适配**：涉及论文写作时，先识别学科属性与具体章节（摘要/绪论/实验/文献综述/结论），不要套用错位模板。

## 硬性约束与反模式

- **绝对禁止编造参考文献、DOI、作者年份或实验数据**：找不到准确出处就诚实标注 `[待核实引用]` 或“未找到支持证据”。
- **禁止把推断说成定论**：无充分对比实验或单一来源的消息，必须明确注明证据等级与局限性。

## 输出规范与自检门禁

- **输出结构**：核心结论摘要 -> 对比维度明细表 -> 分歧与证据缺口分析 -> 可验证出处清单（或符合学术规范的章节正文）。
- **自检门禁**：① 所有数字和引用是否均有来源可查？② 是否区分了事实观测、推断与缺口？③ 对比表的核心维度是否保持统一口径？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 多源资料调研与对比综述 | 证据边界限定、维度表抽取与四层证据分离 | [evidence-synthesis.md](../examples/research/evidence-synthesis.md) |
| 分析论文 (Analyze Paper) | Fabric 论文结构化剖析、评分标准与批判性评估 | [fabric-analyze-paper.md](../examples/research/fabric-analyze-paper.md) |
| 生成报告发现 (Create Report Finding) | 从原始研究发现提炼可复用核心结论与证据链 | [fabric-create-report-finding.md](../examples/research/fabric-create-report-finding.md) |
| 论文大纲审核 · 理工科 | 理工科学位论文方法主线、实验与消融设计审查 | [paper-write-prompt-1.md](../examples/research/paper-write-prompt-1.md) |
| 论文问题与格式检查 | 字词、标点、图表公式编号与学术规范逐项排查 | [paper-write-prompt-12.md](../examples/research/paper-write-prompt-12.md) |
| 论文防 AIGC 与深度润色 | 消除机器写作套话、增强学术逻辑连贯性 | [paper-write-prompt-19.md](../examples/research/paper-write-prompt-19.md) |
| 论文答辩 PPT Draw.io 生成 | 一键生成多页标准论文答辩框架与图文排布 XML | [pptgen-drawio-paper-defense-prompt.md](../examples/research/pptgen-drawio-paper-defense-prompt.md) |

> 查看本类全部 12 条精选案例：[examples/research/INDEX.md](../examples/research/INDEX.md)
