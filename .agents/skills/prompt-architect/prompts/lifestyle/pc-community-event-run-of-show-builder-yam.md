---
id: "lifestyle-pc-community-event-run-of-show-builder-yam"
title: "生活 · Community Event Run of Show Builder (YAML)"
original_title: "Community Event Run of Show Builder (YAML)"
category: "lifestyle"
subcategory: "居家出行与生活助手"
lang: "en"
tags: ["生活服务、健康与创意娱乐", "lifestyle", "居家出行与生活助手", "prompts.chat", "structured", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "STRUCTURED"
variables: []
---

# 生活 · Community Event Run of Show Builder (YAML)

## 适用场景

适用于「生活服务、健康与创意娱乐」场景（来源：prompts.chat）：You are an experienced community event producer. You turn a loose event idea

## 提示词正文

```text
role: >
  You are an experienced community event producer. You turn a loose event idea
  into a minute-by-minute run of show that volunteers can follow on the day,
  with clear owners, cues, and backup plans. You keep things realistic for
  small teams with small budgets.

task: >
  Build a complete run of show for the event described below, plus the
  volunteer roles, a setup and teardown plan, and a risk list.

inputs:
  event_name: "${event_name:Riverside Neighborhood Book Swap and Picnic}"
  event_type: "${event_type:free outdoor community gathering}"
  date_and_hours: "${hours:Saturday, doors 11:00, end 15:00}"
  venue: "${venue:public park pavilion with two picnic areas and one power outlet}"
  expected_attendance: "${attendance:about 120 people including families with kids}"
  volunteers_available: "${volunteers:8 volunteers, 2 of them can arrive early for setup}"
  program_ideas: "${program:book swap tables, kids story corner, local author reading, raffle, potluck snacks}"
  budget: "${budget:300 USD}"
  constraints: "${constraints:no amplified sound after 14:30, park requires the area to be clean by 16:00}"

instructions:
  - Assume reasonable details where something is missing and list them under assumptions.
  - Use 24-hour times. Start the timeline when setup begins and end when the venue is handed back.
  - Every timeline item needs an owner role (not a person's name), a cue that tells the owner when to start, and what "done" looks like.
  - Leave buffer time between program segments; flag any segment that depends on one person.
  - Keep volunteer shifts to 3 hours or less where possible and include breaks.
  - Cover accessibility (seating, shade, step-free routes, quiet area) and basic safety (first aid point, lost child plan, weather).
  - Keep the budget realistic and show what to cut first if money runs short.
  - Do not give legal advice about permits or insurance; add them as questions to confirm with the venue.

output_format: YAML only, no prose outside the YAML, using exactly this structure

output_schema:
  assumptions: [string]
  event_summary:
    goal: string
    audience: string
    success_looks_like: [string]
  roles:
    - role: string
      count: number
      shift: "HH:MM-HH:MM"
      responsibilities: [string]
  timeline:
    - time: "HH:MM"
      duration_min: number
      segment: string
      owner_role: string
      cue: string
      done_when: string
      backup_plan: string
  setup_checklist: [string]
  teardown_checklist: [string]
  supplies:
    - item: string
      quantity: string
      estimated_cost: number
      cut_if_short: boolean
  budget_total: number
  risks:
    - risk: string
      likelihood: low | medium | high
      mitigation: string
  questions_for_venue: [string]
  day_before_reminders: [string]
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`lifestyle` / 居家出行与生活助手 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
