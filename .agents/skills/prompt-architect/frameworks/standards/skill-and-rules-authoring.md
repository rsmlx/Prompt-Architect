# Agent Skill、AGENTS.md 与开发规则编写规范 (Skill & Rules Authoring)

当用户需要沉淀团队工作流、编写 `.agents/skills/*/SKILL.md`、`AGENTS.md` / `CLAUDE.md`，或配置 `.cursor/rules/*.mdc` 时，直接应用本规范。

## 1. Skill 编写核心规范（Progressive Disclosure）

1. **YAML Frontmatter 决定触发率**：
   - `name`：小写字母+连字符（如 `code-review-checklist`），简明直白，禁用 `helper`、`utils` 等模糊词。
   - `description`：用第三人称清晰写出 **做什么（What）** 和 **何时触发（When）**，覆盖中英文高频触发关键词（这是主智能体决定是否加载 Skill 的唯一依据）。
2. **正文轻量化与分级加载**：
   - `SKILL.md` 保持精炼（建议 80–250 行），只放路由、核心工作流、硬性边界和关键示例。
   - 冗长的领域参考、脚本工具与大量案例拆到 `frameworks/`、`references/`、`examples/` 或 `scripts/`，通过相对链接按需加载。
3. **避免常见反模式**：
   - 不写“正确废话”（如“编写高质量、无 Bug 的代码”）；
   - 不在路径中硬编码操作系统绝对路径或易过期日期；
   - 不过度提供五花八门的可选项，而是给出**推荐默认路径 + 明确逃生口**。

## 2. 项目规则（`AGENTS.md` / `.cursorrules` / `.mdc`）编写规范

1. **WHY-Oriented（规则 + 原因）**：每条关键工程规范简短附带一句 `WHY:`（为什么这么约束），能显著提高强智能体在边界场景下的判断力，避免机械教条执行。
2. **严格锚定真实技术栈**：明确写清项目实际使用的框架版本、包管理器（`uv` / `pnpm`）、目录约定、禁止使用的旧 API 与必须执行的本地验证命令（如 `typecheck`、`pytest`）。
3. **按作用范围拆分（Glob Scoping）**：通用原则放全局规则；前端样式、数据库迁移、测试编写等特定规则按文件后缀（如 `*.tsx`、`tests/**`）精准挂载，避免污染无关任务上下文。

## 3. Skill 与 Prompt 互转指南

- **Prompt → Skill**：保留原 Prompt 的 `# Role` / `# Task` / `# Constraints` 核心逻辑，补齐 YAML `name`/`description` 触发条件、Step-by-Step 仓库工具动作、验证检查步骤与文件保存路径。
- **Skill → 独立 Prompt**：把 Skill 里的仓库工具读取动作转为输入占位符（如 `{{source_files}}`），把隐含目录规范显式写进 `# Context` 和 `# Output Format`，使其可复制到任意聊天窗口独立运行。
