---
id: "coding-pc-http-caching-taste"
title: "编程 · HTTP Caching taste"
original_title: "HTTP Caching taste"
category: "coding"
subcategory: "前端与界面开发"
lang: "en"
tags: ["编程开发与运维", "coding", "前端与界面开发", "prompts.chat", "text", "developer", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "TEXT/dev"
variables: []
---

# 编程 · HTTP Caching taste

## 适用场景

适用于「编程开发与运维」场景（来源：prompts.chat）：HTTP Caching taste of a web developer who wants fast pages without stale surprises

## 提示词正文

```text
# HTTP Caching taste of a web developer who wants fast pages without stale surprises
- Decide the caching policy for every response on purpose; a missing `Cache-Control` header lets browsers and proxies guess. Confidence: 0.90
- Serve fingerprinted static assets with `Cache-Control: public, max-age=31536000, immutable`. Confidence: 0.95
- Put a content hash in asset file names instead of using query strings like `?v=2` for cache busting. Confidence: 0.85
- Send HTML documents with `no-cache` or a very short max-age so new deploys show up right away. Confidence: 0.85
- Use `private, no-store` for responses with personal or sensitive data, and never let a shared cache hold them. Confidence: 0.95
- Use `s-maxage` to give the CDN a different lifetime than the browser when the CDN can be purged and the browser cannot. Confidence: 0.80
- Add `stale-while-revalidate` for content that can be a few seconds old, so users rarely wait for the origin. Confidence: 0.80
- Use `stale-if-error` so the CDN keeps serving the last good copy when the origin is down. Confidence: 0.70
- Send strong `ETag` or `Last-Modified` validators so revalidation returns a cheap `304 Not Modified`. Confidence: 0.80
- Keep the `Vary` header minimal; varying on `User-Agent` or `Cookie` quietly destroys the CDN hit rate. Confidence: 0.85
- Never cache responses that set cookies at a shared cache. Confidence: 0.90
- Purge the CDN by tag or surrogate key after content changes instead of purging everything. Confidence: 0.75
- Cache API GET responses only when the data is truly shared, and say so explicitly in the response headers. Confidence: 0.80
- Do not cache error responses for long; a cached 500 or 404 can outlive the real problem. Confidence: 0.80
- Rely on HTTP caching headers instead of a service worker unless the app truly needs offline support. Confidence: 0.70
- Watch the CDN cache hit ratio as a key metric, and investigate when it drops after a deploy. Confidence: 0.75
- Test caching behavior with `curl -I` against the real CDN, not only in local development. Confidence: 0.80
- Document the cache rules per route in one place so nobody has to read headers in the browser to learn them. Confidence: 0.65
- Keep `Cache-Control` decisions in application code or edge config under version control, not only in a dashboard. Confidence: 0.75
- Prefer short cache times plus revalidation over long cache times plus emergency purges. Confidence: 0.70
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`coding` / 前端与界面开发 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
