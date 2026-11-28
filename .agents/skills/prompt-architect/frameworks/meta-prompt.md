# 元提示词与提示工程框架 (`meta-prompt`)

## 定位与触发信号

- **触发信号**：为他人或下游模型编写/重构/优化 Prompt、设计 LangGPT 结构化人设、编写 Fabric Pattern、逆向反编译优秀文章或图片为通用提示词模板、创建 Agent Skill（`SKILL.md`）、以及在 Skill 与独立 Prompt 之间互转。
- **配合规范**：[`prompt-frameworks.md`](standards/prompt-frameworks.md) · [`skill-and-rules-authoring.md`](standards/skill-and-rules-authoring.md) · [`eval-rubric-checklist.md`](standards/eval-rubric-checklist.md)

## 核心框架骨架

### 骨架 1：五步提示词诊断与重构流水线（源自 `fabric-improve-prompt` & `interactive-rtf-meta-prompt-system`）

```text
1. 需求与缺口诊断：目标是什么？目标模型是谁？缺失哪些边界（受众/输入变量/格式/异常处理）？
2. 选定最佳骨架：单轮明确用 RTF；写作传播放 CO-STAR；复杂流程用 RISEN / Anthropic XML；强交互人设用 LangGPT。
3. 注入确定性要素：
   - 明确 {{variable}} 变量名与输入说明；
   - 加入 Few-Shot 示例（格式难描述时）或反模式禁忌清单；
   - 规定缺失事实的兜底行为（标记 [待补充] 而非胡编）。
4. 删减情绪化废话与自相矛盾约束，交付一份可直接复制的完整终稿。
```

### 骨架 2：逆向反编译模板框架（源自 `article-reverse-engineering` & `image-reverse-engineering`）

```text
Step 1（深度解构）：从优秀样本（文章/图片/对话）中拆解骨架维度（结构层级、语气节奏、构图光影、隐含规则）。
Step 2（模式抽象）：把具体内容替换成泛化变量 `{{var}}`，抽出可跨主题复用的不变结构。
Step 3（生成与验证）：输出带变量说明的通用 RTF/XML 模板，并用简短试跑示例校验其可复用性。
```

## 思考、补充与适配清单

1. **先区分“用户要一份提示词”还是“用户要封装成 Skill”**：前者输出单份自包含提示词（用 `{{var}}` 定义外部输入），后者输出遵循 Progressive Disclosure 的 `SKILL.md` + 目录结构。
2. **模型家族微调建议**：
   - **Claude**：善用 XML 标签边界（`<context>`、`<instructions>`、`<output_format>`）与明确思考块；
   - **GPT / Codex**：善用 Markdown 标题/三引号分隔符 + 精确 JSON Schema 与命令级验收标准；
   - **Gemini**：将超长背景材料放在最上方，再在末尾给出角色、任务指令与 Few-Shot 格式锚点。
3. **存在重大开放决策或硬冲突时先问 1–3 个问题**：参考 V1 `references/` 规范，如受众未定或要求“100 字内写完 5 个完整章节”，先请用户拍板再落笔。

## 硬性约束与反模式

- **禁止输出依赖未说明变量的半成品**：所有 `{{占位符}}` 必须清晰标注需要填入什么。
- **禁止照搬过时咒语**：移除“如果你不做到就会被解雇”“深呼吸”等无效措辞，改用清晰指令与质量标准。
- **禁止把“写提示词”错做成“直接完成下游任务”**：当用户说“帮我写一条写周报的提示词”，应交付提示词模板而非替他编造一份周报。

## 输出规范与自检门禁

- **输出结构**：简述所选框架与适配思路（1–2 句）-> 一份完整可复制的主提示词代码块 -> 关键变量说明与简短试用建议（如用户要求“仅输出提示词”，则只保留代码块）。
- **自检门禁**：① 提示词拿去新窗口能否独立运行？② 所有约束是否自洽无冲突？③ 输出格式是否具体可验证？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| Anthropic XML 结构化任务模板 | 用 XML 标签隔离角色、上下文、思考块与输出格式 | [anthropic-xml-structured-task-thinking-pattern.md](../examples/meta-prompt/anthropic-xml-structured-task-thinking-pattern.md) |
| Gemini Few-Shot 分类对齐 | 少样本示例精准锁定标签与理由格式 | [google-gemini-few-shot-classification-formatting.md](../examples/meta-prompt/google-gemini-few-shot-classification-formatting.md) |
| 智能元提示词生成系统 | 交互式收集维度并生成高结构化 RTF 提示词 | [interactive-rtf-meta-prompt-system.md](../examples/meta-prompt/interactive-rtf-meta-prompt-system.md) |
| 文章反编译：结构与风格逆向 | 三层递进逆向拆解范文生成可复用写作模板 | [article-reverse-engineering.md](../examples/meta-prompt/article-reverse-engineering.md) |
| 图片反编译：RTF 通用提示词 | 像素级分析参考图视觉特征并抽象为复用生图模板 | [image-reverse-engineering.md](../examples/meta-prompt/image-reverse-engineering.md) |
| Skill 创建指南 | 规范编写 Agent `SKILL.md` 目录、触发器与工作流 | [skill-create-prompt.md](../examples/meta-prompt/skill-create-prompt.md) |
| LangGPT Role 标准模板 | Role / Profile / Capabilities / Limitations / Workflow 结构 | [langgpt-tpl-role-md.md](../examples/meta-prompt/langgpt-tpl-role-md.md) |
| 优化提示词 (Improve Prompt) | 审查并精炼已有提示词的模糊处与冗余指令 | [fabric-improve-prompt.md](../examples/meta-prompt/fabric-improve-prompt.md) |

> 查看本类全部 13 条精选案例：[examples/meta-prompt/INDEX.md](../examples/meta-prompt/INDEX.md)
