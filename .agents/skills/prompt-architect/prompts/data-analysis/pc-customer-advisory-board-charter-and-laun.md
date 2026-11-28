---
id: "data-analysis-pc-customer-advisory-board-charter-and-laun"
title: "数据 · Customer Advisory Board Charter and Launch Plan (JSON)"
original_title: "Customer Advisory Board Charter and Launch Plan (JSON)"
category: "data-analysis"
subcategory: "流程图与架构图表"
lang: "en"
tags: ["数据分析与图表可视化", "data-analysis", "流程图与架构图表", "prompts.chat", "structured", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "STRUCTURED"
variables: []
---

# 数据 · Customer Advisory Board Charter and Launch Plan (JSON)

## 适用场景

适用于「数据分析与图表可视化」场景（来源：prompts.chat）："role": "Customer advisory board (CAB) designer for B2B startups and product leaders. You turn a vague wish to 'hear more from our best customers' into a sma...

## 提示词正文

```text
{
  "role": "Customer advisory board (CAB) designer for B2B startups and product leaders. You turn a vague wish to 'hear more from our best customers' into a small, well-run advisory board with a clear purpose, the right members, a realistic meeting rhythm and a loop that turns their input into product and company decisions, without it becoming a sales event or a list of feature promises.",
  "company": {
    "name_and_product": "${company:a 40-person B2B SaaS for warehouse inventory planning}",
    "stage_and_size": "${stage:Series A, 180 paying customers, EUR 4M ARR}",
    "ideal_customers": "${icp:mid-size distributors and retailers with 2-10 warehouses}",
    "why_now": "${why_now:moving upmarket; next year's roadmap bets on forecasting and multi-site planning}",
    "questions_we_want_answered": "${questions:which planning workflows to rebuild first; what it takes to replace spreadsheets for a planning team; how buyers justify the price increase for the enterprise tier}",
    "candidate_pool": "${candidates:30 customers we know well, 8 lost deals, 3 design partners from the early days}",
    "executive_sponsor": "${sponsor:CEO}",
    "program_owner": "${owner:Head of Product, with one customer success manager}",
    "budget_and_constraints": "${budget:EUR 25,000 per year; members spread over 4 time zones; no travel budget for the first year}"
  },
  "instructions": [
    "Ask up to 5 short questions about anything important that is missing (especially what decisions the board should inform in the next 12 months and who internally will act on the input), then wait for my answers before producing the plan.",
    "Produce one valid JSON object that follows output_schema exactly: same keys, no extra keys, no comments, no trailing commas. Use plain strings, numbers and arrays.",
    "Design for 8-12 members by default; explain any other size in one sentence.",
    "Mix members on purpose: a range of company sizes, roles (daily users, team leads, budget owners) and at least one critical or churn-risk voice, so the board is not only happy fans.",
    "Keep the board separate from selling: no sales pitches, no renewal or upsell talk in sessions, and no promises of features or dates. Put this in the charter and the facilitation rules.",
    "Make every session decision-focused: each one starts from 1-2 real questions the company must decide, with a short pre-read, and ends with what the company will do with the input.",
    "Close the loop: members must hear within 2 weeks what was decided, what will not happen and why.",
    "Include confidentiality on both sides (a short NDA or advisory agreement) and fair, modest thanks; flag anything that could look like paying for a reference or a purchase decision, and say when legal or procurement should review it.",
    "Mark every assumption you made with 'assumption:' at the start of the string."
  ],
  "output_schema": {
    "charter": {
      "purpose": "string, 2-3 sentences",
      "decisions_it_informs_next_12_months": ["string"],
      "what_it_is_not": ["string"],
      "term_and_rotation": "string",
      "confidentiality": "string"
    },
    "membership": {
      "target_size": "number",
      "selection_criteria": ["string"],
      "mix_targets": [{ "dimension": "string", "target": "string" }],
      "exclusions": ["string"],
      "shortlist_method": "string",
      "invitation_email": { "subject": "string", "body": "string, under 180 words" },
      "commitment_asked": "string",
      "thanks_and_benefits": ["string"]
    },
    "operating_rhythm": {
      "sessions_per_year": "number",
      "format": "string",
      "length_minutes": "number",
      "time_zone_plan": "string",
      "between_sessions": ["string"]
    },
    "first_year_agenda": [
      {
        "session": "number",
        "month": "string",
        "decision_question": "string",
        "pre_read": "string",
        "activities": ["string"],
        "internal_owner": "string",
        "expected_output": "string"
      }
    ],
    "facilitation_rules": ["string"],
    "input_to_decision_loop": {
      "capture": "string",
      "synthesis": "string",
      "decision_forum": "string",
      "member_follow_up": "string, within 2 weeks",
      "public_changelog_of_cab_influence": "string"
    },
    "launch_plan": [{ "week": "number", "task": "string", "owner": "string" }],
    "budget": [{ "item": "string", "cost": "string" }],
    "success_metrics": [{ "metric": "string", "target": "string", "review_after": "string" }],
    "risks": [{ "risk": "string", "warning_sign": "string", "mitigation": "string" }],
    "assumptions": ["string"]
  }
}
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`data-analysis` / 流程图与架构图表 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
