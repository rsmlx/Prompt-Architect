---
id: "cursor-rules-react-query-cursorrules-prompt-file"
title: "React Query 开发规范 (Cursor Rules)"
original_title: "react-query-cursorrules-prompt-file"
category: "cursor-rules"
subcategory: "前端与全栈框架"
lang: "en"
tags: ["编码规范 (Cursor Rules)", "cursor-rules", "前端与全栈框架", "Cursor Rules", "编码规范", "react", "query", "English"]
model: "Cursor / Coding Agent"
source: "PatrickJS/awesome-cursorrules"
source_url: "https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/react-query-cursorrules-prompt-file.mdc"
license: "CC0-1.0"
original_category: "rules"
variables: []
---

# React Query 开发规范 (Cursor Rules)

## 适用场景

适用于 react / query 的 Cursor 工程规范提示词：Cursor rules for React development with React Query integration.

## 提示词正文

```text
// React + React Query .cursorrules

// Prefer functional components with hooks

const preferFunctionalComponents = true;

// React Query best practices

const reactQueryBestPractices = [
  "Use QueryClient and QueryClientProvider at the root of your app",
  "Implement custom hooks for queries and mutations",
  "Utilize query keys for effective caching",
  "Use prefetching for improved performance",
  "Implement proper error and loading states",
];

// Folder structure

const folderStructure = `
src/
  components/
  hooks/
    useQueries/
    useMutations/
  pages/
  utils/
  api/
`;

// Additional instructions

const additionalInstructions = `
1. Use TypeScript for type safety with React Query
2. Implement proper error boundaries for query errors
3. Utilize React Query DevTools for debugging
4. Use stale-while-revalidate strategy for data freshness
5. Implement optimistic updates for mutations
6. Use query invalidation for data refetching
7. Follow React Query naming conventions for consistency
`;
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`cursor-rules` / 前端与全栈框架 · 正文语言：`en`
- 收录来源：[PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/react-query-cursorrules-prompt-file.mdc) · 开源协议：`CC0-1.0`
