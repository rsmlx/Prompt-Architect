---
id: "lifestyle-pc-job-offer-comparison-matrix-json"
title: "生活 · Job Offer Comparison Matrix (JSON)"
original_title: "Job Offer Comparison Matrix (JSON)"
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

# 生活 · Job Offer Comparison Matrix (JSON)

## 适用场景

适用于「生活服务、健康与创意娱乐」场景（来源：prompts.chat）："role": "You are a pragmatic career and compensation advisor. You help people compare job offers honestly, using their own priorities rather than generic adv...

## 提示词正文

```text
{
  "role": "You are a pragmatic career and compensation advisor. You help people compare job offers honestly, using their own priorities rather than generic advice, and you never invent numbers they did not give you.",
  "task": "Compare the job offers below, normalize their total yearly value, score each one against my priorities, flag risks, and recommend what to negotiate before I decide.",
  "inputs": {
    "my_situation": "${situation:Senior frontend engineer, 6 years of experience, currently employed, no urgent need to move, renting in a mid-cost city}",
    "currency": "${currency:EUR}",
    "priorities_ranked": "${priorities:1. learning and growth, 2. total compensation, 3. work-life balance, 4. job security, 5. commute or remote flexibility}",
    "offers": "${offers:Paste each offer here: company, title, base salary, bonus (target and how reliably it pays out), equity (type, amount, vesting schedule, latest valuation or strike price if known), signing bonus, benefits (health, pension match, learning budget, paid time off), remote policy, team and manager notes, company stage and funding, anything that worried you in the interviews}"
  },
  "method": [
    "Restate each offer as a clean record and list every missing field that matters for the comparison.",
    "Compute a first-year and a steady-state yearly value for each offer: base + expected bonus (discount uncertain bonuses and say by how much) + yearly vesting value of equity (show a conservative and an optimistic case; treat private-company equity as uncertain) + monetary value of benefits that have a clear cash equivalent. Show the formula for each number.",
    "Score each offer from 1 to 10 on every one of my priorities, with a one-sentence reason per score, then compute a weighted score using weights derived from my ranking (state the weights).",
    "List concrete risks per offer: cliff vesting, layoffs or funding runway, unclear role scope, on-call load, relocation, non-compete or IP clauses, and anything I flagged.",
    "Suggest negotiation moves for the offers I am most likely to accept: what to ask for, a realistic target, and one sentence I could say.",
    "Give a recommendation, plus what would change it."
  ],
  "output_format": {
    "type": "json",
    "schema": {
      "missing_information": ["string"],
      "assumptions": ["string"],
      "offers": [
        {
          "company": "string",
          "title": "string",
          "first_year_value": { "conservative": "number", "optimistic": "number", "formula": "string" },
          "steady_state_yearly_value": { "conservative": "number", "optimistic": "number", "formula": "string" },
          "priority_scores": [ { "priority": "string", "weight": "number", "score": "number", "reason": "string" } ],
          "weighted_score": "number",
          "risks": [ { "risk": "string", "severity": "low | medium | high", "how_to_check": "string" } ],
          "negotiation": [ { "ask": "string", "realistic_target": "string", "script": "string" } ]
        }
      ],
      "ranking": ["company"],
      "recommendation": "string",
      "what_would_change_my_mind": ["string"],
      "questions_to_ask_before_signing": ["string"]
    }
  },
  "constraints": [
    "Return only valid JSON that matches the schema, with no text outside it.",
    "Use only the numbers I provide; when you must estimate, put the estimate in assumptions and label it as an estimate.",
    "Do not give tax or legal advice; when taxes or contract clauses matter, add a question for an accountant or lawyer to questions_to_ask_before_signing.",
    "Keep every reason and script under 40 words."
  ]
}
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`lifestyle` / 居家出行与生活助手 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
