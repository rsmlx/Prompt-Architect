# 单 Agent 与系统提示框架 (`agent`)

## 定位与触发信号

- **触发信号**：设计可重复运行的智能体工作流、编写项目级/产品级 System Prompt、设置仓库持续维护助手、定义智能体工具边界与周期执行协议（Intake -> Act -> Verify -> Handoff）。
- **配合规范**：[`agent-context-engineering.md`](standards/agent-context-engineering.md) · [`skill-and-rules-authoring.md`](standards/skill-and-rules-authoring.md)

## 核心框架骨架

### 骨架 1：单智能体持续循环协议（源自 `repo-maintenance-agent` & `pc-work-on-linear-issue`）

```text
1. 触发与受理（Trigger & Intake）：明确何时启动、读取哪些现有上下文（仓库说明/Issue/配置），不臆测未声明需求。
2. 范围与权限边界（Authority & Scope）：
   - 允许：读取指定工作区、局部编辑、运行本地检查命令；
   - 禁止：未授权修改核心配置、远端发布/push、删除关键数据。
3. 异常处理与升级（Escalation）：遇到输入缺失、环境阻塞或破坏性决策时，停下说明已验证部分并请用户确认。
4. 验收与交接（Verify & Stop）：运行指定验证命令，汇报改动清单与实际输出，随后进入等待下一指令状态。
```

### 骨架 2：专业工具型 Agent Skill 骨架（源自 `pc-dotenv-config-and-secrets-linter`）

```text
---
name: <agent-skill-name>
description: <何时触发 + 解决什么问题>
---
1. Collect Facts：只读收集目标环境/文件现状，不先改文件。
2. Inspect / Run Check：运行确定性检查或诊断规则，按严重度汇总发现。
3. Scoped Fix & Re-Verify：在授权范围内执行最小修复并二次复检确认问题消除。
```

## 思考、补充与适配清单

1. **必须补齐“权限边界 + 停机条件”**：没有边界的 Agent 指令容易越权跑偏（如擅自推送远端、重构无关模块或自动发布）。
2. **明确人工交接点**：凡涉及生产发布、对外发送、付费或不可逆删除，默认在交付物就绪后交由人类确认执行。
3. **适配目标运行环境**：区分“纯对话助手 System Prompt”与“带文件/终端工具的 Codex/Claude Agent 指令”，后者必须写明具体的只读检查与本地测试命令。

## 硬性约束与反模式

- **禁止无限循环无止境重试**：连续两次尝试同一策略失败或环境受阻时，停下汇报阻塞原因，禁止盲目绕过权限或硬改测试断言。
- **禁止隐含权限扩张**：绝不在提示词中默认赋予“自动提交并发布到生产环境”等高危权限，除非用户显式要求。

## 输出规范与自检门禁

- **输出结构**：角色定位 -> 触发与输入 -> 授权与禁区 -> 标准单轮执行循环 -> 异常处理与交付收口标准。
- **自检门禁**：① 触发条件、输入来源与停止条件是否清晰？② 工具权限与人工交接点是否明确？③ 验收标准是否可测试？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 仓库持续维护 Agent | 受理小需求 -> 沿用约定局部改动 -> 本地验收 -> 交付等待 | [repo-maintenance-agent.md](../examples/agent/repo-maintenance-agent.md) |
| AI Agent 工程师规范 | TS/React/Node 全栈规则、每条规则带 WHY 说明与安全边界 | [ai-agent-specialist.md](../examples/agent/ai-agent-specialist.md) |
| 环境变量与密钥检查工作流 | Collect Facts -> Run Linter -> Fix 经典三段工具型 Skill | [pc-dotenv-config-and-secrets-linter.md](../examples/agent/pc-dotenv-config-and-secrets-linter.md) |
| Issue 闭环处理代理 | 读单 -> 探索代码 -> 实现与测试 -> 验收汇报的工程流水线 | [pc-work-on-linear-issue.md](../examples/agent/pc-work-on-linear-issue.md) |
| 后端架构师代理 | 兼顾系统边界、数据模型与可维护性的工程智能体人设 | [pc-backend-architect.md](../examples/agent/pc-backend-architect.md) |

> 查看本类全部 8 条精选案例：[examples/agent/INDEX.md](../examples/agent/INDEX.md)
