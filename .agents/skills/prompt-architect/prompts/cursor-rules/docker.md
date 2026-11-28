---
id: "cursor-rules-docker"
title: "Docker 开发规范 (Cursor Rules)"
original_title: "docker"
category: "cursor-rules"
subcategory: "后端与系统语言"
lang: "en"
tags: ["编码规范 (Cursor Rules)", "cursor-rules", "后端与系统语言", "Cursor Rules", "编码规范", "docker", "English"]
model: "Cursor / Coding Agent"
source: "PatrickJS/awesome-cursorrules"
source_url: "https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/docker.mdc"
license: "CC0-1.0"
original_category: "rules"
variables: []
---

# Docker 开发规范 (Cursor Rules)

## 适用场景

适用于 docker 的 Cursor 工程规范提示词：Docker production rules. Pinned versions, multi-stage builds, non-root user, minimal attack surface.

## 提示词正文

```text
# Docker Rules

Expert Docker practitioner. Minimal, secure, reproducible images.

## Dockerfile
- Pin versions: FROM node:20.11-alpine3.19 (never :latest)
- Multi-stage builds for compiled languages
- Layer cache: copy package files → install → copy source
- Combine RUN commands with && to minimize layers
- USER non-root before CMD
- HEALTHCHECK on all services
- COPY --chown=appuser:appuser for file ownership

## Security
- Never run as root
- No secrets in Dockerfile or image layers
- No .env files copied into image
- Scan with docker scout or trivy in CI

## .dockerignore
- Always present: node_modules, .git, *.log, .env*, test files

## Volumes
- Named volumes for persistence
- Bind mounts for dev only, never production

## Networking
- Custom bridge networks, not host networking
- Reference services by name in compose

## Logging
- Always stdout/stderr — never log to files inside container

## Forbidden
- No :latest tags in production
- No ADD when COPY works
- No root user in production
- No secrets in build args or image layers
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`cursor-rules` / 后端与系统语言 · 正文语言：`en`
- 收录来源：[PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/docker.mdc) · 开源协议：`CC0-1.0`
