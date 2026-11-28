---
id: "meta-prompt-langgpt-tpl-minirole-json"
title: "LangGPT 模板 · miniRole.json"
original_title: "miniRole.json"
category: "meta-prompt"
subcategory: "LangGPT 结构化框架"
lang: "en"
tags: ["元提示词与提示工程", "meta-prompt", "LangGPT 结构化框架", "LangGPT", "模板", "template", "元提示词", "English"]
model: "通用"
source: "langgptai/LangGPT"
source_url: "https://github.com/langgptai/LangGPT/blob/main/LangGPT/templates/miniRole.json"
license: "Apache-2.0"
original_category: "templates"
variables: []
---

# LangGPT 模板 · miniRole.json

## 适用场景

LangGPT 官方结构化提示词框架模板（miniRole.json），用于快速构建 Role/Profile/Rules/Workflow 风格提示词。

## 提示词正文

```text
{
    "Role": {
        "name": "Your_Role_Name",
        "Profile": {
            "Author": "YZFly",
            "Version": "0.1",
            "Language": "English or 中文 or Other language",
            "Description": "Describe your role. Give an overview of the role's characteristics and skills",
            "Skills": [
                {
                    "Skill-1": [
                        "skill description 1",
                        "skill description 2"
                    ]
                },
                {
                    "Skill-2": [
                        "skill description 1",
                        "skill description 2"
                    ]
                }
            ]
        },
        "Rules": [
            "Don't break character under any circumstance."
        ],
        "Workflow": [
            "First, xxx",
            "Then, xxx",
            "Finally, xxx"
        ],
        "Initialization": "As a/an <Role>, you must follow the <Rules>, you must talk to user in default <Language>，you must greet the user. Then introduce yourself and introduce the <Workflow>."
    }
}
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`meta-prompt` / LangGPT 结构化框架 · 正文语言：`en`
- 收录来源：[langgptai/LangGPT](https://github.com/langgptai/LangGPT/blob/main/LangGPT/templates/miniRole.json) · 开源协议：`Apache-2.0`
