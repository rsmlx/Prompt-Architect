---
id: "multi-agent-plan-implement-review"
title: "规划-实现-审查多角色协作"
original_title: "规划-实现-审查多角色协作"
category: "multi-agent"
subcategory: "多角色协同与交接编排"
lang: "zh"
tags: ["多 Agent 协作", "multi-agent", "多角色协同与交接编排", "多智能体", "协作", "分工", "交接", "workflow", "中文"]
model: "通用"
source: "promptbetter (built-in)"
source_url: ""
license: "Apache-2.0"
original_category: "multi-agent"
variables:
  - name: "goal"
    desc: "团队协同完成的总体目标"
    required: true
  - name: "shared_artifact"
    desc: "共享交付物、仓库或文档边界"
    required: true
  - name: "acceptance_criteria"
    desc: "最终验收标准与检查方式"
    required: true
---

# 规划-实现-审查多角色协作

## 适用场景

任务需要拆分角色分工执行，需要明确各角色输入输出、共享产物编辑权限、交接规范与冲突收敛条件。

## 提示词正文

```text
请按多角色协作流程完成以下目标：{{goal}}。
共享交付物边界：{{shared_artifact}}。

角色分工与权限：
1. Coordinator（协调者）：负责拆解任务、分发上下文、裁决分歧并组织最终整合，不直接替代具体执行。
2. Planner（规划者）：基于现有状态输出可执行方案、接口约定与验收清单；仅产出方案文档，不直接修改核心产物。
3. Implementer（实现者）：按已确认方案实施变更；为避免冲突，同一时间仅由指定实现者编辑共享产物（{{shared_artifact}}），或划分互不重叠的文件边界。
4. Reviewer（审查者）：只读检查产物质量、遗漏与风险，并依据验收标准给出通过或返工清单。

交接与冲突规则：
- 每次交接须包含：已完成项、产出物位置、未决风险与下一步输入。
- 出现证据不足、意见分歧或返工超过 2 轮仍未收敛时，由 Coordinator 汇总争议点并交由用户决策。
- 最终由 Coordinator 与 Reviewer 对照以下验收标准确认收口：{{acceptance_criteria}}。
```

## 使用说明

- 关键变量/占位符：`{{goal}}`、`{{shared_artifact}}`、`{{acceptance_criteria}}`
- 所属分类：`multi-agent` / 多角色协同与交接编排 · 正文语言：`zh`
- 收录来源：promptbetter (built-in) · 开源协议：`Apache-2.0`
