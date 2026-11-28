# 多 Agent 协作框架 (`multi-agent`)

## 定位与触发信号

- **触发信号**：需要拆分多个独立角色协同完成大型任务（如规划者 + 多个并行实现者 + 独立审查者、研究团队、多阶段流水线编排），涉及共享文件防冲突、交接格式契约与分歧仲裁机制。
- **配合规范**：[`agent.md`](agent.md) · [`agent-context-engineering.md`](standards/agent-context-engineering.md)

## 核心框架骨架

### 骨架 1：协调-规划-实现-审查（CPIR）多智能体编排框架（源自 `plan-implement-review`）

```text
角色与唯一写入边界：
- Coordinator（协调者）：拆解子任务、维护全局状态、裁决分歧与最终集成；不直接替代深度实现。
- Planner（规划者）：只读调研并输出方案、接口契约与验收清单；不修改业务源码。
- Implementer（实现者，可并行 N 个）：严格在互斥的文件目录或独立 Worktree/Branch 内执行开发；禁止多人同时改同一文件。
- Reviewer（审查者）：保持只读独立视角，对照验收标准逐项核验，提出通过或阻塞返工项。

标准化交接契约（Handoff Packet）：
1. 已完成项与对应产物路径
2. 验证命令及真实输出
3. 遗留风险与未决假设
4. 下游角色所需输入

收敛与升级协议：
- 同类问题返工超过 2 轮仍未收敛、或出现核心契约冲突时，立即停止由 Coordinator 汇总交由人类拍板。
```

### 骨架 2：并行调研/编排 Swarm 骨架（源自 `pc-paladin-octem-plus-research-swarm` & `pc-orchestration-agent`）

```text
- Fan-Out（扇出）：按互相正交的维度（如不同模块 / 不同竞品 / 不同审查视角）派生子智能体并行采集证据。
- Gate & Merge（门禁汇总）：所有子智能体按统一 Schema 回传结构化结果，由主协调器去重、交叉验证冲突点并合成单一最终报告。
```

## 思考、补充与适配清单

1. **先问自己“是否真需要多 Agent”**：简单单文件或线性能完成的事直接单 Agent 做掉，只有存在明显隔离收益（并行探索多模块、独立只读防自证偏差的 Review、上下文窗口隔离）时再启用多 Agent。
2. **显式切分写入权限**：多 Agent 失败的最大根因是“互相覆盖同一文件”。必须在提示词里写死文件归属边界或使用独立分支/工作树。
3. **适配真实编排能力**：根据当前平台支持的能力（如子智能体工具、并行工作流脚本、或纯文档级人工接力）描述交接动作，不假设不存在的底层 IPC 机制。

## 硬性约束与反模式

- **禁止模糊分工**：不能只写“你们三个合作完成项目”，必须定义每个角色的输入、职责、禁止触碰的文件与输出格式。
- **禁止无止境互踢皮球**：必须设置最大返工轮次（建议 2 轮）与异常升级路径。
- **禁止自审自通**：写代码的实现者不应自己免检通过最终验收，至少安排独立视角或客观测试门禁。

## 输出规范与自检门禁

- **输出结构**：团队拓扑与角色职责表 -> 共享产物编辑权限矩阵 -> 标准交接清单格式 -> 分歧处理与最终验收责任归属。
- **自检门禁**：① 是否存在两个角色同时写同一个文件的冲突风险？② 交接契约是否清晰可执行？③ 是否有明确的升级停止条件？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 规划-实现-审查多角色协作 | CPIR 四角色分工、编辑边界隔离、交接规范与 2 轮收敛上限 | [plan-implement-review.md](../examples/multi-agent/plan-implement-review.md) |
| 多源调研协同集群 (Research Swarm) | 多智能体并行检索、证据交叉核验与结构化汇总模式 | [pc-paladin-octem-plus-research-swarm.md](../examples/multi-agent/pc-paladin-octem-plus-research-swarm.md) |
| 主控编排代理 (Orchestration Agent) | Supervisor 路由分发、子任务状态监控与聚合输出结构 | [pc-orchestration-agent-powerplatformsuperv.md](../examples/multi-agent/pc-orchestration-agent-powerplatformsuperv.md) |

> 查看本类全部 3 条精选案例：[examples/multi-agent/INDEX.md](../examples/multi-agent/INDEX.md)
