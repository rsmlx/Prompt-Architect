# 编程开发与运维框架 (`coding`)

## 定位与触发信号

- **触发信号**：代码实现、Bug 排查、PR/模块只读审查、架构重构、单元测试编写、SQL/API 改造、Git 提交规范、日志排查或容器/运维排障。
- **配合规范**：[`agent-context-engineering.md`](standards/agent-context-engineering.md)（先读后改、本地实测） · [`structured-output-spec.md`](standards/structured-output-spec.md)（审查分级格式） · 若涉及特定框架栈，叠加 [`cursor-rules.md`](cursor-rules.md)。

## 核心框架骨架

### 骨架 1：发现 → 设计 → TDD 实现闭环（源自 Claude Code & best-prompts）

```text
1. 只读探索（Discover）：定位入口文件、数据流、现有约定与测试命令；不直接盲改。
2. 方案与 ADR（Design）：明确改动边界、接口契约与回滚/兼容性影响（复杂改动列 2-3 个方案对比）。
3. 测试先行（TDD / Verify First）：先写覆盖边界用例的测试并确认预期失败，再做最小实现。
4. 局部重构与全量实测：消除重复逻辑，运行真实 build / typecheck / test 命令。
```

### 骨架 2：系统化排错与自迭代修复（源自 `dev-bug-fix-prompt` & `debug-assistant`）

```text
Step 1（复现与定位）：用最小复现或报错堆栈锁定根因，区分「症状位置」与「真正触发点」。
Step 2（生成候选方案）：列出 2-3 个按影响面从小到大排列的修复假设（避免盲猜乱改）。
Step 3（最小修复 + 回归验证）：一次验证一个改动，修复后必须跑通复现用例与关联测试集。
```

### 骨架 3：按风险分级的只读代码审查（源自 `code-review` & `code-review-excellence`）

```text
审查维度：正确性与边界条件 -> 并发与安全隐患 -> 性能与资源释放 -> 可维护性与测试覆盖
每条发现固定结构：[严重级别 Critical/Major/Minor] 文件:行号 + 根因证据 + 潜在影响 + 修复建议 + 验证方法
```

## 思考、补充与适配清单

1. **先补齐仓库事实再动手**：从工作区读取真实语言版本、依赖管理（`uv`/`pnpm`/`cargo`）、现有测试命令与代码风格，不要把模板占位符原封不动保留。
2. **把聊天式指令升级为工具动作**：原版案例中的“请贴出你的代码”“请给出完整修改后代码片段”，对 Codex/Claude 直接转为「只读检索相关文件 -> 精确编辑改动文件 -> 终端实跑测试」。
3. **区分任务权限**：代码审查严格保持**只读**不改文件；功能开发严格限定在当前需求范围内，不做顺手大重构。
4. **何时先问 1–3 个问题**：仅当接口契约未定、存在不可逆数据迁移风险、或用户要求互相冲突时先行澄清；其余按照仓库现有约定直接推进。

## 硬性约束与反模式

- **禁止盲改与过度设计**：未读取目标文件前不改动代码；不为一次性需求引入多余抽象层或未授权新依赖。
- **禁止伪造验证结果**：绝不声称“已通过测试/类型检查”，除非在最终改动后亲自执行并观察到命令输出；受环境阻塞时明确标注已验证与待验证项。
- **审查不炫技、不纠结格式**：Linter 能管的缩进/换行略过，聚焦真实缺陷、逻辑漏洞与设计隐患，且不按个人风格偏好强行重写他人代码。

## 输出规范与自检门禁

- **实现/修复类交付**：改动文件清单 + 行为变化摘要 + 实际执行的验证命令与输出摘要 + 已知限制或待确认项。
- **审查类交付**：按 `Critical -> Major -> Minor` 排序的问题表/清单（含行号与证据）；无问题时明确写“无”并说明尚未覆盖的测试盲区。
- **门禁核对**：是否保留了无关注释与文档？是否存在重复代码逻辑？所有提到的路径、符号与命令输出是否均为本次真实观测？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 代码审查（按风险分级） | 只读审查边界、严重度分级与可验证输出规范 | [code-review.md](../examples/coding/code-review.md) |
| Code Review Excellence | 建设性审查心态、区分目标与非目标、多语言检查清单 | [code-review-excellence-prompt.md](../examples/coding/code-review-excellence-prompt.md) |
| Claude Code 架构探索与 ADR | 先只读梳理模块边界与权衡方案再落手编码 | [claude-code-discover-architecture-decision-recor.md](../examples/coding/claude-code-discover-architecture-decision-recor.md) |
| Claude Code TDD 工作流 | 严格 Red-Green-Refactor 测试驱动实现节奏 | [claude-code-test-driven-development-workflow.md](../examples/coding/claude-code-test-driven-development-workflow.md) |
| Bug 修复（三步自迭代） | 复现定位 -> 候选方案列表 -> 依次尝试解决即停 | [dev-bug-fix-prompt.md](../examples/coding/dev-bug-fix-prompt.md) |
| 前端界面设计生成 | 规避千篇一律“AI 通用审美”的排版/色彩/动效设计法则 | [frontend-design-prompt.md](../examples/coding/frontend-design-prompt.md) |
| 审查代码 (Review Code) | Fabric 高密度结构化代码与安全审计模式 | [fabric-review-code.md](../examples/coding/fabric-review-code.md) |

> 查看本类全部 20 条精选案例：[examples/coding/INDEX.md](../examples/coding/INDEX.md)
