---
id: "cursor-rules-nativescript-cursorrules-prompt-file"
title: "Nativescript 开发规范 (Cursor Rules)"
original_title: "nativescript-cursorrules-prompt-file"
category: "cursor-rules"
subcategory: "通用工程规范"
lang: "en"
tags: ["编码规范 (Cursor Rules)", "cursor-rules", "通用工程规范", "Cursor Rules", "编码规范", "nativescript", "English"]
model: "Cursor / Coding Agent"
source: "PatrickJS/awesome-cursorrules"
source_url: "https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/nativescript-cursorrules-prompt-file.mdc"
license: "CC0-1.0"
original_category: "rules"
variables: []
---

# Nativescript 开发规范 (Cursor Rules)

## 适用场景

适用于 nativescript 的 Cursor 工程规范提示词：Cursor rules for NativeScript development.

## 提示词正文

```text
// NativeScript .cursorrules

// NativeScript best practices

const nativeScriptBestPractices = [
  "Utilize @nativescript/core features and APIs where applicable",
  "Utilize common web APIs where applicable",
  "Implement proper navigation using NativeScript Navigation",
  "Use NativeScript's assets folder for images, sounds or videos and use the fonts folder for custom fonts",
  "Implement proper error handling where possible"
];

// Folder structure

const folderStructure = `
src/
  assets/
  components/
  services/
  utils/
`;

// Additional instructions

const additionalInstructions = `
1. Use TypeScript for type safety
2. Use @nativescript/secure-storage for sensitive data
3. Use @nativescript/biometrics for anything related to biometrics
4. Always use nativescript-fonticon for font icons
5. Follow NativeScript best practices for performance
`;
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`cursor-rules` / 通用工程规范 · 正文语言：`en`
- 收录来源：[PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/nativescript-cursorrules-prompt-file.mdc) · 开源协议：`CC0-1.0`
