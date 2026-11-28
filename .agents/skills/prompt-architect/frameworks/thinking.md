# 深度思考与决策分析框架 (`thinking`)

## 定位与触发信号

- **触发信号**：重大方案权衡与取舍、论证可靠性与逻辑谬误审查、红队对抗（Red Teaming）压力测试、安全风险与威胁建模、复杂系统因果梳理、深度辩论分析或商业/技术盲区诊断。
- **配合规范**：[`reasoning-verification.md`](standards/reasoning-verification.md) · [`eval-rubric-checklist.md`](standards/eval-rubric-checklist.md)

## 核心框架骨架

### 骨架 1：论证检验与逻辑谬误扫描（源自 `fabric-analyze-claims` & `find_logical_fallacies`）

```text
1. 拆分主张（Claims）：从复杂论述中剥离出每一条核心断言（剥离修辞与情绪）。
2. 证据评级（Evidence Audit）：逐条核对支撑证据强度（实证/权威引用/孤例/无证据断言）。
3. 谬误与偏见扫描：检测偷换概念、幸存者偏差、虚假二分、稻草人谬误、相关当因果。
4. 反方视角与修正建议：给出最有力反驳及使原论证成立所需补足的条件。
```

### 骨架 2：红队攻防与风险推演（源自 `fabric-t-red-team-thinking` & `pc-red-team-mode`）

```text
1. 锚定目标对象（TARGET）与核心前提（ASSUMPTIONS）。
2. 挖掘隐藏脆弱点：假设哪些前提最容易在真实压力下崩塌？哪些边界场景未覆盖？
3. 构造最坏失效路径（Failure Modes / Threat Scenarios）：说明攻击路径或失效链条与影响半径。
4. 给出缓解与防御加固方案：按投入产出比排序，明确如何验证加固有效。
```

### 骨架 3：DSRP 系统思维与多方案框架重构（源自 `fabric-identify-dsrp-systems` & `create_better_frame`）

```text
- Distinctions（区隔）：什么属于系统内、什么属于外部环境？概念边界是否混淆？
- Systems（系统）：核心组件如何分层嵌套？
- Relationships（关系）：谁影响谁、存在哪些反馈回路或时间滞后？
- Perspectives（视角）：从不同利益相关方看，同一矛盾如何重新定义？
```

## 思考、补充与适配清单

1. **避免无的放矢的批判**：先准确还原原方案或原观点的最强版本（Steelmanning），再进行红队攻击和盲区拆解。
2. **补充约束条件**：在帮用户做决策分析时，主动对齐“时间窗口、预算上限、不可妥协底线、可承受的最坏结果”。
3. **材料不足不编造证据**：参考 OpenAI 核验范式，凡引用材料未提及的事实直接标出“材料未提供依据”。

## 硬性约束与反模式

- **禁止和稀泥式“各有优缺点”**：对比或决策分析必须指出在**什么前提下选 A、什么前提下选 B**，并给出明确推荐及理由。
- **禁止把标签当分析**：不能只扔一个“这是滑坡谬误”，必须指出原文哪句话、基于什么逻辑跳步构成了该谬误。
- **红队模式仅限防御与质量加固**：用于查漏补缺、架构抗压与逻辑健壮性提升，绝不生成恶意攻击利用代码或绕过安全规则的内容。

## 输出规范与自检门禁

- **输出结构**：核心判断（TL;DR） -> 关键假设与证据审计表 -> 隐藏风险/反脆弱失效路径 -> 可执行缓解建议与决策条件。
- **自检门禁**：① 是否清晰区分了“事实观测”与“主观推论”？② 是否给出了可落地的决策阈值或验证方式？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 分析论断 (Analyze Claims) | 逐条拆解主张、评估证据充分性与可信度评级 | [fabric-analyze-claims.md](../examples/thinking/fabric-analyze-claims.md) |
| 逻辑谬误识别 | 系统扫描常见逻辑漏洞与认知偏误并定位原句 | [fabric-find-logical-fallacies.md](../examples/thinking/fabric-find-logical-fallacies.md) |
| 红队思维推演 | 主动扮演挑刺者检验计划或架构的抗脆弱性 | [fabric-t-red-team-thinking.md](../examples/thinking/fabric-t-red-team-thinking.md) |
| 红队审查模板 (RED TEAM MODE) | 带 `TARGET` / `HIDDEN_ASSUMPTIONS` 占位符的结构化压测提示 | [pc-red-team-mode.md](../examples/thinking/pc-red-team-mode.md) |
| 威胁场景建模 | 基于威胁模型拆解攻击面、滥用路径与防御控制 | [fabric-create-threat-scenarios.md](../examples/thinking/fabric-create-threat-scenarios.md) |
| DSRP 系统思维拆解 | 从区隔、系统、关系、视角四维度重构复杂问题 | [fabric-identify-dsrp-systems.md](../examples/thinking/fabric-identify-dsrp-systems.md) |
| OpenAI 逐步推理与出处核验 | 仅基于 `<articles>` 原文引证作答，未找到直接声明 | [openai-stepwise-reasoning-grounded-verification.md](../examples/thinking/openai-stepwise-reasoning-grounded-verification.md) |

> 查看本类全部 12 条精选案例：[examples/thinking/INDEX.md](../examples/thinking/INDEX.md)
