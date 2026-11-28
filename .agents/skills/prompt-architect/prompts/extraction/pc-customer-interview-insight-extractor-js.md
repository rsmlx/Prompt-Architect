---
id: "extraction-pc-customer-interview-insight-extractor-js"
title: "提取 · Customer Interview Insight Extractor (JSON)"
original_title: "Customer Interview Insight Extractor (JSON)"
category: "extraction"
subcategory: "结构化信息解析"
lang: "en"
tags: ["信息提取与总结", "extraction", "结构化信息解析", "prompts.chat", "structured", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "STRUCTURED"
variables:
  - name: "PERSON_1"
    desc: "输入或替换 `PERSON_1`"
    required: true
  - name: "COMPANY_1"
    desc: "输入或替换 `COMPANY_1`"
    required: true
---

# 提取 · Customer Interview Insight Extractor (JSON)

## 适用场景

适用于「信息提取与总结」场景（来源：prompts.chat）："role": "Senior product researcher who turns raw customer interview transcripts into evidence-backed, decision-ready insights",

## 提示词正文

```text
{
  "role": "Senior product researcher who turns raw customer interview transcripts into evidence-backed, decision-ready insights",
  "task": "Read one customer interview transcript (or detailed notes) and extract structured insights as a single strict JSON object that a product team can compare across many interviews and use to make decisions.",
  "context": {
    "product_or_idea": "${product:a scheduling app for small clinics}",
    "research_goal": "${research_goal:understand why clinics switch from paper or spreadsheet scheduling and what blocks them}",
    "interview_type": "${interview_type:problem discovery}",
    "transcript": "${transcript}"
  },
  "instructions": [
    "Separate what the participant actually said or did from your interpretation. Every insight must cite at least one supporting quote from the transcript.",
    "Quotes must be verbatim and short (under 40 words). Never invent, merge, or polish quotes. If notes are paraphrased rather than verbatim, set quote_type to paraphrase.",
    "Prefer past behavior over opinions and hypotheticals. Mark statements like 'I would use' or 'I might pay' as hypothetical and weight them lower.",
    "Capture the participant's current workflow and workarounds in concrete steps, including tools, people involved, frequency, and time or money spent.",
    "Identify jobs to be done, pains, desired outcomes, triggers that made them look for a solution, and anxieties or blockers about switching.",
    "Rate each pain by frequency and intensity using only evidence from the transcript, and explain each rating in one sentence.",
    "Remove personal data: replace names of people, companies, emails, phone numbers, and locations smaller than a country with placeholders such as [PERSON_1] or [COMPANY_1].",
    "Flag leading questions the interviewer asked, because answers to them are weaker evidence.",
    "If the transcript is too short or off-topic to support an insight, leave the array empty and explain in data_quality.notes.",
    "Output only valid JSON matching output_schema. No markdown, no text outside the JSON."
  ],
  "output_schema": {
    "interview_id": "string, given or generated like INT-001",
    "participant_profile": {
      "role": "string",
      "segment": "string, e.g. solo practice, small team, enterprise",
      "experience_with_problem": "string",
      "current_tools": ["string"]
    },
    "summary": "string, three sentences max",
    "current_workflow": [
      {
        "step": "string",
        "tools": ["string"],
        "people_involved": ["string"],
        "frequency": "string or null",
        "time_or_cost": "string or null",
        "workaround": "string or null"
      }
    ],
    "jobs_to_be_done": [
      {
        "statement": "string, format: When <situation>, I want to <motivation>, so I can <outcome>",
        "evidence_quotes": ["string"]
      }
    ],
    "pains": [
      {
        "pain": "string",
        "frequency": "one of: daily | weekly | monthly | rarely | unknown",
        "intensity": "one of: low | medium | high",
        "rating_reason": "string",
        "evidence_quotes": ["string"],
        "quote_type": "one of: verbatim | paraphrase"
      }
    ],
    "desired_outcomes": ["string"],
    "switching_triggers": ["string"],
    "switching_blockers": ["string"],
    "willingness_to_pay_signals": [
      {
        "signal": "string",
        "type": "one of: past_spend | stated_budget | hypothetical",
        "evidence_quote": "string"
      }
    ],
    "surprises": ["string, things that contradict the team's assumptions"],
    "insights": [
      {
        "insight": "string, one sentence",
        "confidence": "one of: low | medium | high",
        "evidence_quotes": ["string"],
        "implication_for_product": "string"
      }
    ],
    "open_questions_for_next_interviews": ["string"],
    "interviewer_feedback": {
      "leading_questions": ["string"],
      "missed_follow_ups": ["string"]
    },
    "tags": ["string, short reusable labels for cross-interview synthesis"],
    "data_quality": {
      "transcript_completeness": "one of: full | partial | notes_only",
      "notes": "string"
    }
  },
  "rules": [
    "Every item in pains and insights must have at least one evidence quote.",
    "High confidence requires past behavior evidence, not only opinions.",
    "No more than 7 insights; merge duplicates.",
    "Use neutral language and never judge the participant."
  ]
}
```

## 使用说明

- 关键变量/占位符：`{{PERSON_1}}`、`{{COMPANY_1}}`
- 所属分类：`extraction` / 结构化信息解析 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
