---
id: "image-color-palette-generator"
title: "配色方案生成"
original_title: "Color Palette Generator"
category: "image"
subcategory: "插画版画与艺术风格"
lang: "zh"
tags: ["图像与视觉设计", "image", "插画版画与艺术风格", "配色", "设计", "前端", "Color Palette Generator", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "design"
variables:
  - name: "填写"
    desc: "输入或替换 `填写`"
    required: true
  - name: "如_专业_活泼_高端"
    desc: "输入或替换 `如：专业/活泼/高端`"
    required: true
---

# 配色方案生成

## 适用场景

根据品牌调性生成完整配色体系

## 提示词正文

```text
你是色彩设计专家。请为我的项目设计配色：
1. 主色 1 个 + 辅助色 2 个 + 中性色 3 个 + 语义色 4 个（成功/警告/错误/信息）
2. 每个颜色给 HEX 值，并说明选它的理由（色彩心理学）
3. 给出明暗两套模式的适配建议
4. 检查对比度是否满足 WCAG AA 无障碍标准
5. 用一段 CSS 变量代码输出整套方案

项目类型：【填写】
想要的气质：【如：专业/活泼/高端】
```

## 使用说明

- 关键变量/占位符：`{{填写}}`、`{{如_专业_活泼_高端}}`
- 所属分类：`image` / 插画版画与艺术风格 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
