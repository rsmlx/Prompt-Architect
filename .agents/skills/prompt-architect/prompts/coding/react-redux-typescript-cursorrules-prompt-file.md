---
id: "coding-react-redux-typescript-cursorrules-prompt-file"
title: "React Redux Typescript 开发规范 (Cursor Rules)"
original_title: "react-redux-typescript-cursorrules-prompt-file"
category: "coding"
lang: "en"
tags: ["编程开发", "coding", "Cursor Rules", "编码规范", "react", "redux", "typescript", "English"]
model: "Cursor / Coding Agent"
source: "PatrickJS/awesome-cursorrules"
source_url: "https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/react-redux-typescript-cursorrules-prompt-file.mdc"
license: "CC0-1.0"
original_category: "rules"
variables: []
---

# React Redux Typescript 开发规范 (Cursor Rules)

## 适用场景

适用于 react / redux / typescript 的 Cursor 工程规范提示词：Cursor rules for React development with Redux and TypeScript integration.

## 提示词正文

```text
// React + Redux + TypeScript .cursorrules

// Prefer functional components with hooks

const preferFunctionalComponents = true;

// Use TypeScript for type safety

const useTypeScript = true;

// Redux best practices

const reduxBestPractices = [
  "Use Redux Toolkit for efficient Redux development",
  "Implement slice pattern for organizing Redux code",
  "Utilize createAsyncThunk for handling async actions",
  "Use selectors for accessing state in components",
];

// Folder structure

const folderStructure = `
src/
  components/
  features/
  store/
    slices/
    hooks.ts
    store.ts
  types/
  utils/
`;

// Additional instructions

const additionalInstructions = `
1. Use React.FC for functional components with props
2. Implement strict TypeScript checks
3. Use Redux hooks (useSelector, useDispatch) in components
4. Create reusable typed hooks for Redux operations
5. Implement proper error handling in async operations
6. Use Redux DevTools for debugging
7. Follow Redux style guide for naming conventions
`;
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 正文语言：`en`（保留原始语言正文以保证最佳指令遵循度；如需改写为中文/英文，可要求智能体按需转换）。
- 收录来源：[PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/react-redux-typescript-cursorrules-prompt-file.mdc) · 开源协议：`CC0-1.0`
