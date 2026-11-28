---
id: "cursor-rules-react-components-creation-cursorrules-prompt-fil"
title: "React Components Creation 开发规范 (Cursor Rules)"
original_title: "react-components-creation-cursorrules-prompt-file"
category: "cursor-rules"
subcategory: "前端与全栈框架"
lang: "en"
tags: ["编码规范 (Cursor Rules)", "cursor-rules", "前端与全栈框架", "Cursor Rules", "编码规范", "react", "components", "creation", "English"]
model: "Cursor / Coding Agent"
source: "PatrickJS/awesome-cursorrules"
source_url: "https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/react-components-creation-cursorrules-prompt-file.mdc"
license: "CC0-1.0"
original_category: "rules"
variables: []
---

# React Components Creation 开发规范 (Cursor Rules)

## 适用场景

适用于 react / components / creation 的 Cursor 工程规范提示词：Cursor rules for React component creation and development.

## 提示词正文

```text
# Cursor Rules

## Whenever you need a React component

1. Carefully consider the component's purpose, functionality, and design

2. Think slowly, step by step, and outline your reasoning

3. Check if a similar component already exists in any of the following locations
   1. packages/ui/src/components
   2. apps/spa/src/components

4. If it doesn't exist, generate a detailed prompt for the component, including:
   - Component name and purpose
   - Desired props and their types
   - Any specific styling or behavior requirements
   - Mention of using Tailwind CSS for styling
   - Request for TypeScript usage

5. URL encode the prompt.

6. Create a clickable link in this format:
   [ComponentName](https://v0.dev/chat?q={encoded_prompt})

7. After generating, adapt the component to fit our project structure:
   - Import
     - common shadcn/ui components from <ui_package_alias>@repo/ui/components/ui/</ui_package_alias>
     - app specific components from <app_package_alias>@/components</app_package_alias>
   - Ensure it follows our existing component patterns
   - Add any necessary custom logic or state management

Example prompt template:
"Create a React component named {ComponentName} using TypeScript and Tailwind CSS. It should {description of functionality}. Props should include {list of props with types}. The component should {any specific styling or behavior notes}. Please provide the full component code."

Remember to replace placeholders like <ui_package_path> and <app_package_alias> with the actual values used in your project.
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`cursor-rules` / 前端与全栈框架 · 正文语言：`en`
- 收录来源：[PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/react-components-creation-cursorrules-prompt-file.mdc) · 开源协议：`CC0-1.0`
