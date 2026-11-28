---
name: prompt-architect
description: Use when a user wants to search, retrieve, apply, or add reusable prompts in the prompt library, or asks to write, improve, or adapt an AI prompt, system prompt, or agent instruction. 适用于检索/调用已汇总的常用提示词、收录新提示词，以及编写、改写或优化 Prompt 与 Agent 指令。
---

# Prompt Architect

Manage and use a lightweight, Markdown-based prompt library for fast retrieval, while supporting custom prompt drafting and refinement when no saved prompt fits.

## Mode 1: 检索与快速使用（默认优先）

When the user asks to find, pick, apply, or reuse a prompt (or makes a prompt request that likely matches an existing template):

1. Read [`prompts/INDEX.md`](prompts/INDEX.md) first. Do not preload all prompt files upfront.
2. Match candidates by category, use case, or tags. If the library grows large, grep `tags:` or keywords inside `prompts/` to narrow down.
3. Read only the top 1–3 matched files under `prompts/<category>/<slug>.md`.
4. **Single clear match**: Substitute any known `{{variables}}` from the user's message, keep unresolved required variables clearly marked, and return one copyable prompt—or execute the prompt directly when the user asked for the downstream output itself.
5. **Multiple plausible matches**: Briefly list 2–3 candidates with their use cases and ask the user to choose one.
6. **No match**: Fall back to Mode 3 to draft a custom prompt.

## Mode 2: 收录与整理新提示词

When the user asks to save, add, organize, or update a prompt in the library:

1. Read [`prompts/_TEMPLATE.md`](prompts/_TEMPLATE.md) and [`prompts/INDEX.md`](prompts/INDEX.md).
2. Create or update `prompts/<category>/<slug>.md` using the standard YAML frontmatter (`id`, `title`, `category`, `tags`, `model`, `variables`) and the three sections (`## 适用场景`, `## 提示词正文`, `## 使用说明`). Reuse an existing category folder or create a new lowercase hyphenated category folder when appropriate.
3. Add or update the corresponding row in [`prompts/INDEX.md`](prompts/INDEX.md) so future lookups remain single-read fast.
4. Confirm the saved file path, search tags, and declared `{{variables}}`.

## Mode 3: 从头编写 / 改写定制提示词

When no saved prompt fits or the user asks to design or rewrite a prompt from scratch:

1. **Decide whether to draft or interview**:
   - **Draft immediately** when the user provides a clear brief, or asks to skip questions / proceed with defaults.
   - **Interview first** (1–3 concise questions, one decision per question, and stop without drafting a fallback prompt in that turn) ONLY when a material decision is undecided (such as audience, role split, or one-off vs. recurring mode), essential direction is missing, or explicit requirements materially conflict.
2. **Consult only the relevant domain guide** from `references/` when drafting or after the user resolves open questions:

| Downstream deliverable or workflow | Reference |
| --- | --- |
| Drafting, editing, or transforming text for an audience | [Writing](references/writing.md) |
| A generated image or static visual | [Image](references/image.md) |
| A moving image, shot sequence, or edited video | [Video](references/video.md) |
| A scoped implementation, repair, or review in a codebase | [Coding](references/coding.md) |
| A reusable assistant workflow with triggers, tools, or repeated obligations | [Agent and automation](references/agent.md) |
| A workflow with distinct agent roles and handoffs | [Multi-agent](references/multi-agent.md) |
| A synthesis grounded in research sources | [Research](references/research.md) |
| A dataset transformation, measurement, or comparison | [Data analysis](references/data-analysis.md) |

3. **Deliver the prompt**: Return one primary, copyable prompt in the user's language and requested format, preserving all confirmed constraints and using clear `{{variables}}` for reusable inputs. If the resulting prompt is broadly reusable, briefly offer to save it to `prompts/` via Mode 2.
