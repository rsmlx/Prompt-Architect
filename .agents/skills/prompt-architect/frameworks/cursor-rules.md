# 编码规范框架 (`cursor-rules`)

## 定位与触发信号

- **触发信号**：为特定技术栈（Next.js、React、Vue/Nuxt、Svelte、FastAPI、Django、Rust、Flutter、Swift 等）编写或遵守项目级规范、生成 `.cursor/rules/*.mdc` / `AGENTS.md` / `CLAUDE.md`，或防止强智能体在某技术栈下写出过时 API 与过度设计。
- **配合规范**：[`skill-and-rules-authoring.md`](standards/skill-and-rules-authoring.md) · [`coding.md`](coding.md)

## 核心框架骨架

### 骨架 1：技术栈系统规则标准结构（源自 `awesome-cursorrules`）

```markdown
---
description: "一句话说明本规则覆盖的技术栈与触发场景"
globs: "**/*.{ts,tsx}"
alwaysApply: false
---
# 角色定位与核心原则
You are a senior engineer specializing in {{tech_stack}}.

## 1. 目录结构与模块边界（附灵活性声明）
- 沿用现有仓库目录约定；仅在新建模块时采用推荐结构。

## 2. 强制编码标准（WHY-Oriented）
- [Rule]：具体可执行的约束。
  > WHY: 一句话解释为什么这样约束（防止教条误用）。

## 3. 框架版本与禁区（Anti-Patterns）
- 明确禁止过时写法（如 Next.js App Router 混用 pages 路由、TS 滥用 any、Svelte 5 用旧写法）。

## 4. 错误处理、测试与验证命令
- 给出类型检查、Lint 与单测命令。
```

### 骨架 2：通用工程纪律规则（源自 `anti-overengineering` & `clean-code`）

```text
- KISS / YAGNI：先用最简单可工作的方案，不在无需求时预埋抽象工厂。
- 命名与常量：消除魔法数字，函数只做一件事，保持浅层嵌套（Early Return）。
- DRY 但不过度耦合：相同逻辑出现三次或同步变更风险高时再抽共用 helper。
```

## 思考、补充与适配清单

1. **先查项目真实版本再套规则**：读取 `package.json`、`pyproject.toml`、`Cargo.toml` 或 `go.mod`，确认究竟是 React 18 还是 19、Next.js App Router 还是 Pages、Svelte 4 还是 5、FastAPI Pydantic v1 还是 v2。
2. **加入灵活性声明**：参考优秀 Cursor Rules 的惯例，显式标明“若现有项目已有组织约定，优先顺应项目现状而非强行重构迁移”。
3. **裁剪冗余规则**：不要把 React 规则塞进纯 Python 脚本任务；按文件后缀或任务类型精准注入所需部分。
4. **用户要“配置规则文件” vs “按规则写代码”**：前者按 `.mdc` / `AGENTS.md` 格式输出可落盘文件；后者把规范内化为本次编码的约束清单。

## 硬性约束与反模式

- **禁止跨版本混写 API**：不能在 Svelte 5 中生成 `$:` 反应式语句，不能在 Next.js App Router 中混用 `getServerSideProps` 或随意加 `"use client"`。
- **禁止只写空泛口号**：拒绝“写出干净、高性能的代码”，必须落到具体类型约束、状态管理边界或错误处理写法。
- **禁止无脑覆盖项目现有结构**：避免仅因模板偏好而擅自移动已有目录或替换已选定的状态库。

## 输出规范与自检门禁

- **生成规则文件时**：提供完整 YAML frontmatter（`description`、`globs`、`alwaysApply`）+ 分级规范正文 + 验证命令清单。
- **自检门禁**：每条核心规则是否准确匹配当前仓库依赖版本？是否包含禁用过时写法与具体验证动作？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| Next.js App Router 规范 | Server/Client 组件边界、路由、数据获取与 SEO 约定 | [nextjs-app-router-cursorrules-prompt-file.md](../examples/cursor-rules/nextjs-app-router-cursorrules-prompt-file.md) |
| React + TypeScript + Shadcn UI | 类型安全、组件拆分与 Tailwind/Shadcn 组合规范 | [cursor-ai-react-typescript-shadcn-ui-cursorrules.md](../examples/cursor-rules/cursor-ai-react-typescript-shadcn-ui-cursorrules.md) |
| Vue 3 + Nuxt 3 + TypeScript | Composition API、Pinia 与 Nuxt 自动导入约定 | [vue-3-nuxt-3-typescript-cursorrules-prompt-file.md](../examples/cursor-rules/vue-3-nuxt-3-typescript-cursorrules-prompt-file.md) |
| Python FastAPI 最佳实践 | 异步路由、依赖注入、Pydantic 校验与分层架构 | [python-fastapi-best-practices-cursorrules-prompt.md](../examples/cursor-rules/python-fastapi-best-practices-cursorrules-prompt.md) |
| Rust 通用工程规范 | 所有权借用、错误传播、异步并发与测试规范 | [rust-general.md](../examples/cursor-rules/rust-general.md) |
| 反过度工程纪律 (Anti-Overengineering) | 控制复杂度、拒绝过早抽象与过度设计 | [anti-overengineering.md](../examples/cursor-rules/anti-overengineering.md) |
| 整洁代码准则 (Clean Code) | 命名、常量化、单一职责与注释规范 | [clean-code.md](../examples/cursor-rules/clean-code.md) |

> 查看本类全部 14 条精选案例：[examples/cursor-rules/INDEX.md](../examples/cursor-rules/INDEX.md)
