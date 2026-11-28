---
id: "cursor-rules-typescript-react-nextui-supabase-cursorrules-pro"
title: "Typescript React Nextui Supabase Cursorrules Promp 开发规范 (Cursor Rules)"
original_title: "typescript-react-nextui-supabase-cursorrules-promp"
category: "cursor-rules"
subcategory: "前端与全栈框架"
lang: "en"
tags: ["编码规范 (Cursor Rules)", "cursor-rules", "前端与全栈框架", "Cursor Rules", "编码规范", "typescript", "react", "nextui", "supabase", "cursorrules"]
model: "Cursor / Coding Agent"
source: "PatrickJS/awesome-cursorrules"
source_url: "https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/typescript-react-nextui-supabase-cursorrules-promp.mdc"
license: "CC0-1.0"
original_category: "rules"
variables: []
---

# Typescript React Nextui Supabase Cursorrules Promp 开发规范 (Cursor Rules)

## 适用场景

适用于 typescript / react / nextui / supabase 的 Cursor 工程规范提示词：Cursor rules for TypeScript development with React, NextUI, and Supabase integration.

## 提示词正文

```text
# Codebase Overview

This codebase appears to be part of a web application built using TypeScript, React, and various NextUI components. It is structured to support a landing page, authentication flows, and a dashboard for logged-in users. The application integrates with Supabase for backend services, including authentication and database interactions.

# Stack and Key Technologies

Frontend Framework: React
TypeScript: Used for type-safe code across the frontend.
NextUI: A React UI library used for building the UI components like buttons, modals, inputs, etc.
Supabase: An open-source Firebase alternative used for backend services like authentication, database, and storage.
Next.js: Likely used as the React framework, indicated by the usage of next/navigation and server utilities.
Iconify: For icons across the application.

Purpose and Functionality

## Authentication

The application includes a comprehensive authentication flow:
Login: Users can log in using email/password or GitHub OAuth. The login logic is handled in frontend/app/(landing-page)/login/action.ts.
Signup: New users can sign up with an email and password. The signup logic is also in frontend/app/(landing-page)/login/action.ts.
Logout: Users can log out, with the logic located in frontend/app/(landing-page)/logout/action.ts.
Email Confirmation: The application handles email confirmation through a callback route in frontend/app/auth/callback/confirm/route.ts.

## User Interface

Landing Page: Contains components like SubmitButton, LoginPage, and LogoutModal to facilitate user interactions.
Dashboard: For logged-in users, showing personalized content and a sidebar for navigation within the dashboard.
Error Handling: A generic error component is used to display errors and provide a retry mechanism.

## Navigation and Layout

Navbar: A responsive navbar for the landing page and possibly other public pages.
Sidebar: A collapsible sidebar for the dashboard, indicating a more complex, multi-page application structure for authenticated users.
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`cursor-rules` / 前端与全栈框架 · 正文语言：`en`
- 收录来源：[PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/typescript-react-nextui-supabase-cursorrules-promp.mdc) · 开源协议：`CC0-1.0`
