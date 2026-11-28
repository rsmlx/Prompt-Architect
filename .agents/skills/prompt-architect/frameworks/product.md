# 产品管理与效率办公框架 (`product`)

## 定位与触发信号

- **触发信号**：需求分析与拆解（从想法到可执行 Spec）、编写 PRD 与敏捷 User Story、竞品分析、商业计划书评估、会议纪要整理、产品反馈提炼、演讲 Keynote 提纲、商务邮件打磨、简历 STAR 改写或模拟面试与谈判准备。
- **配合规范**：[`structured-output-spec.md`](standards/structured-output-spec.md) · [`eval-rubric-checklist.md`](standards/eval-rubric-checklist.md)

## 核心框架骨架

### 骨架 1：想法 → 需求拆解 → PRD 与验收标准（源自 `dev-requirement-prompt` & `prd-generator`）

```text
Step 1（业务目标与用户画像）：谁在什么场景下遇到什么痛点？成功指标是什么？
Step 2（核心路径与边界拆解）：P0 必做主路径 / 异常与空状态处理 / 明确不做的 Scope Out。
Step 3（结构化交付）：
  - PRD 模式：背景目标 -> 用户故事（As a... I want... So that...）-> 功能清单与优先级 -> 非功能约束 -> 可测验收标准（Given/When/Then）。
  - 敏捷用户故事（Agility Story）：返回包含 Topic / User Story / Acceptance Criteria 的标准结构。
```

### 骨架 2：职场沟通与求职决策辅助骨架（源自 `resume-optimizer` & `negotiation-coach`）

```text
- 简历/汇报优化：采用「背景动作（Action）+ 工具/方案 + 量化成果（Metrics）」STAR 原则，严禁虚构经历。
- 会议纪要与邮件：结论前置（BLUF），拆出「已定决议 / 责任人+截止时间 / 待定阻塞」，保持语气得体简练。
- 面试/谈判模拟：先拆清底线（BATNA）、对方诉求与潜在刁难问题，给出分场景应答策略。
```

## 思考、补充与适配清单

1. **先识别业务阶段与约束**：做 PRD 或需求分析时，先弄清是“从 0 到 1 验证 MVP”还是“现有产品迭代”，结合项目真实架构边界估算可行性。
2. **补充隐含异常分支**：用户往往只说主流程，智能体应主动补全权限校验、空状态、并发冲突、错误提示与埋点指标。
3. **求职/商业场景严格禁止造假**：优化简历或 BP 时，缺失的量化数字必须留占位符 `[填写具体百分比/金额]`，不得替用户编造战绩。

## 硬性约束与反模式

- **禁止空洞需求描述**：拒绝“提升用户体验”“支持智能搜索”等不可验收表述，必须转化为具体行为与可测试阈值。
- **禁止不设优先级**：所有需求必须区分 `P0 / P1 / P2` 或 Must / Should / Won't，防止需求无限膨胀。

## 输出规范与自检门禁

- **输出结构**：目标与范围 -> 核心结构化产出（PRD / 拆解清单 / 纪要 / 优化稿）-> 风险与未决项。
- **自检门禁**：① 每条核心需求是否有可测验收标准？② 是否清晰界定了 Scope Out（本期不做项）？③ 量化指标缺项是否真实留空标注？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 需求理解与分析 | 信息收集 -> 需求拆解 -> 可测验收标准工程化三步法 | [dev-requirement-prompt.md](../examples/product/dev-requirement-prompt.md) |
| 产品需求文档生成 (PRD) | 将碎片化想法转为结构完整、含异常与指标的 PRD | [prd-generator.md](../examples/product/prd-generator.md) |
| 生成 PRD (Fabric Create PRD) | 高密度标准化产品需求规格书结构 | [fabric-create-prd.md](../examples/product/fabric-create-prd.md) |
| 敏捷用户故事 (Agility Story) | 输出结构化 JSON 用户故事与验收标准 | [fabric-agility-story.md](../examples/product/fabric-agility-story.md) |
| 分析产品反馈 | 从海量用户评价中提炼高频痛点、好评亮点与产品改进优先级 | [fabric-analyze-product-feedback.md](../examples/product/fabric-analyze-product-feedback.md) |
| 会议纪要整理 | 结构化提取决议、待办责任项与风险点 | [meeting-notes-organizer.md](../examples/product/meeting-notes-organizer.md) |
| 简历优化师 & 面试模拟 | 猎头视角 STAR 法则量化打磨简历与实战模拟追问 | [resume-optimizer.md](../examples/product/resume-optimizer.md) |

> 查看本类全部 15 条精选案例：[examples/product/INDEX.md](../examples/product/INDEX.md)
