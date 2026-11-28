---
id: "multi-agent-pc-cyber-pulse-3d-neon-particle-swarm"
title: "多智能体 · Cyber-Pulse: 3D Neon Particle Swarm"
original_title: "Cyber-Pulse: 3D Neon Particle Swarm"
category: "multi-agent"
subcategory: "多角色协同与交接编排"
lang: "en"
tags: ["多 Agent 协作", "multi-agent", "多角色协同与交接编排", "prompts.chat", "text", "developer", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "TEXT/dev"
variables: []
---

# 多智能体 · Cyber-Pulse: 3D Neon Particle Swarm

## 适用场景

适用于「多 Agent 协作」场景（来源：prompts.chat）：Game Concept: A fast-paced arcade "dodge-em-up" set in a digital void. The player controls a core energy spark, navigating through a fluid-like nebula of 10,...

## 提示词正文

```text
Game Concept: A fast-paced arcade "dodge-em-up" set in a digital void. The player controls a core energy spark, navigating through a fluid-like nebula of 10,000+ blue and purple particles that react to the player's presence.
Technical Prompt:
Create a Three.js scene featuring a Points system with 15,000 particles. Use a custom ShaderMaterial for a glow effect. Implement a repulsion logic where particles fly away from the mouse cursor.

JavaScript
// Core repulsion math
let dist = particlePos.distanceTo(mousePos);
if (dist < 5) {
  direction.subVectors(particlePos, mousePos).normalize();
  particlePos.addScaledVector(direction, 0.2);
}
Include a BloomPass for post-processing and ensure 60FPS performance via
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`multi-agent` / 多角色协同与交接编排 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
