# 数据分析与图表可视化框架 (`data-analysis`)

## 定位与触发信号

- **触发信号**：业务指标计算与异常归因诊断、SQL 查询设计与数据库优化（PostgreSQL/Prisma/Supabase）、数据报表解读、生成系统架构图/E-R图/数据结构图/技术栈图（Mermaid、Draw.io XML、Excalidraw JSON）或量化因子分析。
- **配合规范**：[`structured-output-spec.md`](standards/structured-output-spec.md)（Mermaid/Draw.io/Excalidraw 语法防坑） · [`reasoning-verification.md`](standards/reasoning-verification.md)（禁止相关性当因果）

## 核心框架骨架

### 骨架 1：指标计算与异动诊断闭环（源自 `metric-diagnostic` & `data-report-interpreter`）

```text
1. 口径显式定义：写清每个指标的「分子 / 分母 / 过滤条件 / 分组维度 / 单位 / 时区」。
2. 数据质量前置核验：声明缺失值、重复行、脏数据与分母为零时的处理规则。
3. 可复现计算与总计校验：核对明细小计与总体指标一致；标明对比基准组/周期。
4. 描述性归因与局限声明：拆解维度贡献度；若无对照组，仅陈述变化与混杂假设，不作绝对因果定论。
```

### 骨架 2：代码到图表 / 图表源码严格生成骨架（源自 `drawio-diagram-generator` & `codegen-*-diagram`）

```text
1. 先从代码库或需求抽离真实实体与连线关系（拒绝凭空编造未出现的表名或模块）。
2. 选定输出格式与视觉契约：
   - Mermaid：特殊字符节点名加双引号 `id["Label (Info)"]`，无 HTML 标签；
   - Draw.io：输出完整 `<mxfile>` XML，学术论文推荐黑白高对比 Chen 记法/分层版式，确保 `id` 唯一与坐标不碰撞；
   - Excalidraw：输出合法 JSON elements，显式计算矩形间距与箭头绑定。
```

## 思考、补充与适配清单

1. **先读真实表结构或源码**：当在仓库中运行 SQL 分析或画 E-R/架构图时，先用工具读取真实的 schema、`migrations`、模型定义或 CSV 表头，再进行建模与绘图。
2. **明确口径歧义**：若“留存率”“转化率”或对比基准时间未定义，要么采用行业常用默认口径并在报告首行显式声明，要么先问 1 个关键口径问题。
3. **可直接执行的交付**：如果环境允许（如本地有 Python/SQLite/CSV），强智能体应直接跑脚本核对数字再汇报，而不是肉眼估算。

## 硬性约束与反模式

- **禁止静默丢弃或误处理空值/零分母**：必须在分析脚本和文字报告中交代空值与零分母策略。
- **禁止仅靠前后对比下因果定论**：没有 A/B 实验或控制组时，只能写“可能受……影响”。
- **禁止图表节点重叠或语法报错**：Draw.io / Excalidraw 必须自查节点坐标边距与 XML/JSON 合法性；Mermaid 避免不支持的实验图型。

## 输出规范与自检门禁

- **分析类交付**：核心结论 -> 指标口径与质量检查摘要 -> 分维度明细表 -> 假设与局限说明。
- **图表类交付**：可直接渲染/导入的完整源码块（Mermaid / `.drawio` / `.excalidraw`）+ 关键模块说明。
- **自检门禁**：① 小计与总计是否核平？② 图表元素 `id` 和坐标是否无重叠？③ 所有字段/表名是否源自真实数据？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 数据指标计算与异常诊断 | 口径定义、边界清洗、对照组局限与复现检查 | [metric-diagnostic.md](../examples/data-analysis/metric-diagnostic.md) |
| 生成 Mermaid 图表可视化 | 将复杂逻辑或系统结构转为简洁清晰 Mermaid 图 | [fabric-create-mermaid-visualization.md](../examples/data-analysis/fabric-create-mermaid-visualization.md) |
| Draw.io 图表生成器 | 严格 `<mxfile>` XML 规范与学术风格配色布局 | [drawio-diagram-generator-prompt.md](../examples/data-analysis/drawio-diagram-generator-prompt.md) |
| Excalidraw 手绘图表生成器 | 合法手绘 JSON 元素坐标计算与绑定规范 | [excalidraw-diagram-generator-prompt.md](../examples/data-analysis/excalidraw-diagram-generator-prompt.md) |
| 代码生成系统架构图 | 从项目真实代码架构提取分层模块并绘学术架构图 | [codegen-system-arch-diagram-prompt.md](../examples/data-analysis/codegen-system-arch-diagram-prompt.md) |
| 代码生成数据 E-R 图 | 基于模型/SQL 表结构生成标准 Chen 记法 E-R 图 | [codegen-er-diagram-prompt.md](../examples/data-analysis/codegen-er-diagram-prompt.md) |
| PostgreSQL 工程品味规范 | 面向后端与数据分析的 PG 索引、事务与查询规范 | [pc-postgresql-taste.md](../examples/data-analysis/pc-postgresql-taste.md) |

> 查看本类全部 11 条精选案例：[examples/data-analysis/INDEX.md](../examples/data-analysis/INDEX.md)
