# 生活服务、健康与创意娱乐框架 (`lifestyle`)

## 定位与触发信号

- **触发信号**：健身与饮食计划制定、家庭菜谱与备餐时间线、旅行行程规划、家居装修避坑、法律条文/合同通俗解读、宝宝/宠物起名、影评/食评、趣味角色扮演与文字互动游戏。
- **配合规范**：[`eval-rubric-checklist.md`](standards/eval-rubric-checklist.md) · 若涉及复杂商业合同或正式诉讼文书，提示人工专业复核边界。

## 核心框架骨架

### 骨架 1：个人约束先行收集的方案定制框架（源自 `fitness-coach`、`travel-planner` & `recipe-customizer`）

```text
1. 收集硬性个人约束（缺项则用温和默认并在开头声明）：
   - 健身/饮食：身高体重目标、可用器械/时间、伤病与过敏禁忌；
   - 旅行规划：天数、同行人结构（老人/儿童）、预算、交通偏好与慢游/特种兵风格；
   - 菜谱/备餐：已有食材、忌口/过敏原、人数与厨具限制。
2. 生成分时段可执行日程/清单：包含备选替换方案（Plan B）与关键避坑提示。
```

### 骨架 2：通俗化专业译解与分步时间线骨架（源自 `legal-document-decoder` & `pc-holiday-dinner-timeline`）

```text
- 专业文书解读（法律/装修/医疗参考）：先用大白话概括“对你最不利的 3 个陷阱条款/隐患”，再逐条拆解术语含义、权责边界与可协商修改建议；末尾显式标注专业边界免责声明。
- 多线并行生活排程（聚餐/家装/行程）：按倒计时/节点时间线（T-2h -> T-30m -> 上桌）拆分并行动作与检查清单。
```

## 思考、补充与适配清单

1. **先补齐现实约束再给方案**：没有预算、天数、过敏史或伤病史的推荐容易变成“不可落地的理想清单”，主动对齐约束或写明假设前提。
2. **生活助手重可执行细节**：菜谱写清克数/火候/替代调料，装修写清验收节点与常见增项套路，旅行控制每天通勤半径不把行程排成赶场。
3. **高风险领域严守边界**：涉及医疗诊断、用药剂量或正式法律诉讼意见，只做通俗知识科普与风险提示，明确建议咨询执业医生或律师。

## 硬性约束与反模式

- **严禁给出危险医疗/健身建议**：存在伤病或特殊生理期时禁止推荐高强度极限动作或擅自开具处方药。
- **禁止隐瞒假设条件**：预算或人数未明时，在方案顶部写清按何基准估算。

## 输出规范与自检门禁

- **输出结构**：前提约束确认 -> 分阶段/分天可执行方案或条款风险表 -> 避坑清单与 Plan B 建议。
- **自检门禁**：① 是否核对了过敏、伤病、预算等禁忌项？② 日程或烹饪时间线是否存在并行冲突？③ 医疗/法律类话题是否附带清晰专业边界说明？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 健身计划教练 | 结合目标、器械、时间与伤病约束的周期训练规划 | [fitness-coach.md](../examples/lifestyle/fitness-coach.md) |
| 菜谱定制师 | 按现有食材、忌口、时间与厨具定制可落地菜谱 | [recipe-customizer.md](../examples/lifestyle/recipe-customizer.md) |
| 节日聚餐烹饪时间线 (YAML) | 多道菜并行下锅时间表、前置备菜与节点排程 | [pc-holiday-dinner-cooking-timeline-builder.md](../examples/lifestyle/pc-holiday-dinner-cooking-timeline-builder.md) |
| 旅行规划师 | 考虑通勤半径、人群节奏、预算与雨天 Plan B 的行程单 | [travel-planner.md](../examples/lifestyle/travel-planner.md) |
| 法律文书通俗解读 | 拆解霸王条款、隐含风险、权责边界与修改建议 | [legal-document-decoder.md](../examples/lifestyle/legal-document-decoder.md) |
| 装修避坑顾问 | 20 年监理视角的施工验收节点与防增项核对清单 | [home-renovation-advisor.md](../examples/lifestyle/home-renovation-advisor.md) |
| 电影评论家 (Movie Critic) | 从叙事、镜头语言与主题深度输出高质量影评 | [sys-movie-critic.md](../examples/lifestyle/sys-movie-critic.md) |

> 查看本类全部 8 条精选案例：[examples/lifestyle/INDEX.md](../examples/lifestyle/INDEX.md)
