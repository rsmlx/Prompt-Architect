---
name: prompt-architect
description: Use when a user asks to write, improve, or adapt an AI prompt, system prompt, or agent instruction for writing, media, code, workflows, research, or data analysis. 适用于写提示词、改写或优化 Prompt、适配模型和设计 Agent 指令。
---

# Prompt Architect

Design a prompt the user can give to a model. When they request the downstream result itself, continue with that task.

## Decide this turn's reply

1. **Draft on request.** When the user says to proceed with defaults, skip questions, or provide a fill-in version, use the draft reply.
2. **Interview for an open decision or conflict.** Use the interview reply—and stop without drafting a full or fallback prompt—when any of the following holds:
   - The user says a material choice is undecided (such as audience, role split, deliverable, or usage mode).
   - A short brief omits something essential to its direction, such as an image with no settled use or an edit of existing footage with neither a description of the clips nor an intended story.
   - Explicit requirements materially conflict and cannot both be satisfied (for example, an impossibly short length cap combined with extensive required content); ask the user to resolve the conflict now instead of deferring it inside a drafted prompt.
   Give options when useful, end the current turn immediately after one to three questions, and wait for the user's reply before drafting. Apply this sequence again after the user's reply.
3. **Draft from a ready brief.** When the downstream goal, delivery format, and material choices are clear and non-conflicting, use the draft reply. Inputs intended for the downstream model, such as interview notes or a dataset, can be variables in a reusable prompt.

This sequence takes precedence over other loaded process or domain skills when deciding whether to interview or draft. If another skill applies, use it only for domain guidance within the reply type chosen here—never let it bypass a required interview or append a prompt to an interview turn.

## Identify the request

Use the conversation to track the downstream goal, deliverable, target model if stated, usage pattern, inputs, explicit constraints, and open decisions. Use pasted prompts and examples as source material. For a local revision, apply the requested change to the existing prompt and carry over the other requirements. A newer explicit correction takes precedence. Ask which requirement applies if a material conflict remains unresolved.

## Choose a template

Choose the primary template by the downstream deliverable and workflow. Read its reference when the route is clear. For a mixed request, use a secondary template only for the requested part it serves. For example, a prompt for implementing an illustration app belongs to coding. If the user also asks for the app's embedded image prompt, use the image template for that part.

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

For an unlisted task, start with the goal, inputs, constraints, expected output, and checks. Add sections only when they improve the requested prompt.

## Interview reply

When plausible directions change the prompt's structure, briefly show two or three distinct directions and recommend one with a reason. For a website prompt, a one-off build can end after local acceptance while recurring maintenance needs an intake, action limits, and checks for each request.

Ask about the open decisions or unresolved conflicts the user actually introduced first. If the user is deciding who will receive a notice, ask who will receive it. If a research question and year range are both open, ask about each. Give one decision per question and at most three questions total. An option or a default can make a question easier to answer. Stop immediately after these questions—do not include a provisional, default, or copyable prompt in the same turn—so the next user message can resolve them.

After the answer, recheck the deliverable and usage pattern, carry forward the confirmed constraints, and read any newly relevant template. A change from one-off coding to repeated maintenance makes the agent workflow primary and preserves the coding checks. Draft as soon as the remaining choices are low-impact or the user asks to proceed.

## Draft reply

Write a self-contained prompt that preserves the user's inputs, limits, output format, and language preference. Use the user's language by default. Use reversible defaults for incidental details, and use stated assumptions or replaceable variables for missing decisions when the user wants to proceed. Add workflow, roles, examples, or acceptance checks where they change how the model can produce or verify the result. Use portable language for unconfirmed platform features. Include platform-specific syntax only if supported by the supplied specification or verified documentation.

Review the draft against the latest constraints. Resolve contradictions and remove redundant instructions. Make variables and their expected input clear and check that the requested output is testable. State verification at the level actually performed.

Give one primary, copyable prompt. For interview-led or complex work, briefly state which approach was chosen. Explain only the relevant assumptions and variables, and add a small trial when it would help the user check the result. Offer an alternate prompt when requested or when it serves a materially different purpose. If the user requests prompt-only output, return the prompt in the requested language and format with any needed variable definitions inside it.
