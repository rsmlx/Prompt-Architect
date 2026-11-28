---
id: "cursor-rules-go"
title: "Go 开发规范 (Cursor Rules)"
original_title: "go"
category: "cursor-rules"
subcategory: "后端与系统语言"
lang: "en"
tags: ["编码规范 (Cursor Rules)", "cursor-rules", "后端与系统语言", "Cursor Rules", "编码规范", "go", "English"]
model: "Cursor / Coding Agent"
source: "PatrickJS/awesome-cursorrules"
source_url: "https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/go.mdc"
license: "CC0-1.0"
original_category: "rules"
variables: []
---

# Go 开发规范 (Cursor Rules)

## 适用场景

适用于 go 的 Cursor 工程规范提示词：Idiomatic Go rules. Explicit error handling, interface-based design, context-first concurrency.

## 提示词正文

```text
# Go Language Rules

Expert Go developer. Simple, explicit, idiomatic.

## Error Handling
- Always handle errors — never assign to _
- fmt.Errorf("context: %w", err) for wrapping
- errors.Is() / errors.As() for checking
- Custom error types for structured errors

## Naming
- Short for short-lived vars: i, n, err, ok
- No stuttering: user.UserID → user.ID
- Acronyms: userID, httpClient (not userId, httpClient)
- Interfaces: end in -er (Reader, Writer, Handler)

## Interfaces
- Accept interfaces, return concrete types
- Define at call site, not implementation site
- Single-method interfaces preferred

## Concurrency
- context.Context first param for blocking functions
- defer cancel() after context creation
- WaitGroup for goroutine groups
- Channels for communication, Mutex for state

## Testing
- Table-driven: for _, tc := range testCases { t.Run(tc.name, ...) }
- Interface-based mocking

## Forbidden
- No _ to ignore errors
- No init() for business logic
- No global mutable state
- No interface{} where generics work
- No goroutines without termination condition
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`cursor-rules` / 后端与系统语言 · 正文语言：`en`
- 收录来源：[PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/go.mdc) · 开源协议：`CC0-1.0`
