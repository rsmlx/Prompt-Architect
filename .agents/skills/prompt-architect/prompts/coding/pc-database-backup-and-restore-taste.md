---
id: "coding-pc-database-backup-and-restore-taste"
title: "编程 · Database Backup and Restore taste"
original_title: "Database Backup and Restore taste"
category: "coding"
subcategory: "DevOps 与终端运维"
lang: "en"
tags: ["编程开发与运维", "coding", "DevOps 与终端运维", "prompts.chat", "text", "developer", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "TEXT/dev"
variables: []
---

# 编程 · Database Backup and Restore taste

## 适用场景

适用于「编程开发与运维」场景（来源：prompts.chat）：Database Backup and Restore taste of an SRE who only trusts backups that have been restored

## 提示词正文

```text
# Database Backup and Restore taste of an SRE who only trusts backups that have been restored
- A backup does not count until it has been restored successfully; schedule automated restore tests at least weekly. Confidence: 0.95
- Write down the RPO and RTO for every database and choose the backup method that meets them, not the other way around. Confidence: 0.90
- Combine full base backups with continuous WAL or binlog archiving so you can restore to any point in time. Confidence: 0.90
- Use proven tools like pgBackRest, WAL-G or managed snapshots instead of a hand-written `pg_dump` cron job for large databases. Confidence: 0.85
- Keep logical dumps as a second layer for single-table restores and cross-version migrations. Confidence: 0.75
- Follow the 3-2-1 rule: three copies, two storage types, one copy in another region or account. Confidence: 0.90
- Store backups in a separate cloud account with write-once or object-lock retention so an attacker cannot delete them. Confidence: 0.90
- Encrypt every backup at rest and in transit, and keep the encryption keys somewhere the backups themselves do not live. Confidence: 0.95
- Never take backups from the primary when a replica can serve them, but check that the replica is not lagging. Confidence: 0.75
- Alert when a backup is missing, late, smaller than expected or fails verification, not only when the job exits non-zero. Confidence: 0.90
- Record checksums for each backup and verify them before marking the backup as good. Confidence: 0.85
- Keep a written, tested runbook for a full restore that someone on call can follow at 3 a.m. Confidence: 0.90
- Time every restore drill and track the duration as a metric against the RTO. Confidence: 0.80
- Use tiered retention, for example daily for two weeks, weekly for three months and monthly for a year. Confidence: 0.75
- Restore into an isolated environment first and run sanity queries before touching production. Confidence: 0.85
- Back up roles, grants, extensions and configuration along with the data, or the restore will not actually run. Confidence: 0.80
- Mask or delete personal data in restored copies used for staging and debugging. Confidence: 0.85
- Treat backup deletion as a privileged action that needs two people. Confidence: 0.70
- Include schema migration state in the backup so the application and database versions match after a restore. Confidence: 0.70
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`coding` / DevOps 与终端运维 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
