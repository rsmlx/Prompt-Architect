---
id: "coding-api-doc-writer"
title: "API 文档撰写"
original_title: "API Doc Writer"
category: "coding"
subcategory: "架构设计与系统实现"
lang: "zh"
tags: ["编程开发与运维", "coding", "架构设计与系统实现", "API", "文档", "后端", "API Doc Writer", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "coding"
variables:
  - name: "在此粘贴"
    desc: "输入或替换 `在此粘贴`"
    required: true
---

# API 文档撰写

## 适用场景

为接口生成规范的 API 文档

## 提示词正文

```text
你是技术文档专家。请为我的接口生成文档：
1. 每个接口包含：功能说明、请求方法/路径、请求参数表（含类型/必填/示例）、响应示例（成功+各错误码）
2. 标注鉴权方式和限流规则
3. 给出 curl 和 JavaScript 两种调用示例
4. 补充常见错误排查表
5. 输出为 Markdown 格式，可直接放入项目 docs

接口代码或描述：

【在此粘贴】
```

## 使用说明

- 关键变量/占位符：`{{在此粘贴}}`
- 所属分类：`coding` / 架构设计与系统实现 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
