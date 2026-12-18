<a id="top"></a>

<div align="center">

<img src="assets/hero-banner.png" alt="Prompt-Architect Hero Banner" width="100%" />

<h1>Prompt-Architect</h1>

<p>
  <strong>A Pure-Markdown Cognitive Framework &amp; Skill Extension for Strong Coding Agents (Codex · Claude Code · Antigravity · Cursor)</strong>
</p>

<p>
  <em>Framework-First · Examples On-Demand · Think Before Acting — Distilled from 2,399 Open-Source Prompts &amp; Official Engineering Guides</em>
</p>

<p>
  <a href="README.md">简体中文</a> &nbsp;·&nbsp; <strong>English</strong>
</p>

<p>
  <a href="#domain-frameworks"><img src="https://img.shields.io/badge/Domain_Frameworks-16-0EA5E9?style=for-the-badge&logo=blueprint&logoColor=white" alt="16 Domain Frameworks" /></a>
  <a href="#engineering-standards"><img src="https://img.shields.io/badge/Engineering_Standards-6-06B6D4?style=for-the-badge&logo=checklist&logoColor=white" alt="6 Engineering Standards" /></a>
  <a href="#domain-frameworks"><img src="https://img.shields.io/badge/Curated_Examples-186-6366F1?style=for-the-badge&logo=bookstack&logoColor=white" alt="186 Curated Examples" /></a>
  <a href="#structure"><img src="https://img.shields.io/badge/Format-Pure_Markdown-10B981?style=for-the-badge&logo=markdown&logoColor=white" alt="Pure Markdown" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-F59E0B?style=for-the-badge&logo=apache&logoColor=white" alt="Apache-2.0 License" /></a>
</p>

<p>
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#workflow">4-Stage Loop</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#usage-examples">Usage Modes</a> &nbsp;·&nbsp;
  <a href="#domain-frameworks">16 Frameworks</a> &nbsp;·&nbsp;
  <a href="#engineering-standards">6 Standards</a> &nbsp;·&nbsp;
  <a href="#credits">Credits</a>
</p>

</div>

---

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧭 2,399 → 16 Full-Domain Distillation</h3>
      All 16 categories preserved without pruning. We distilled 2,399 high-star prompts and official engineering guides into <strong>16 domain execution frameworks</strong> complete with skeletons, adaptation checklists, anti-patterns, and verification gates.
    </td>
    <td width="50%" valign="top">
      <h3>📐 6 Cross-Domain Engineering Standards</h3>
      Built-in specs covering <strong>CO-STAR / LangGPT / XML</strong> framework selection, agent context engineering, anti-hallucination verification, <strong>JSON / Mermaid / Draw.io</strong> contracts, 5-dimension eval gates, and <code>SKILL.md</code> authoring.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📚 186 Curated Bilingual Examples</h3>
      Organized cleanly across all 16 domains (<code>94</code> Chinese, <code>90</code> English, <code>2</code> bilingual) with full original text and verified open-source attribution — loaded strictly on demand.
    </td>
    <td width="50%" valign="top">
      <h3>⚡ Zero-Dependency Native Discovery</h3>
      100% pure Markdown using the native <code>.agents/skills/</code> convention. Works out of the box with <strong>Codex, Claude Code, Antigravity, and Cursor</strong> with zero runtime, scripts, or database setup.
    </td>
  </tr>
</table>

---

<a id="architecture"></a>

## 🏛️ Architecture: Why a Three-Layer Design?

For modern agents with strong reasoning, repository exploration, and terminal execution capabilities, stuffing thousands of raw chat-box prompts into context causes severe retrieval noise and degrades performance with legacy phrasing like *"please paste your code here"* or *"act as a world-class expert"*. We engineered a **progressive-disclosure three-layer architecture**:

<div align="center">
  <img src="assets/architecture-overview.png" alt="Prompt-Architect Three-Layer Architecture" width="94%" />
</div>

| Dimension | Legacy Raw Prompt Collections | Prompt-Architect Three-Layer Engine |
| :--- | :--- | :--- |
| **Signal-to-Noise & Context Budget** | Dumps hundreds of raw prompts into search, bloating context | **Intent router loads 1 concise distilled framework** first; examples stay lazy-loaded |
| **Agent Capability Alignment** | Assumes copy-paste chat loops (*"paste your logs below"*) | Automatically upgrades instructions to **read-before-edit, tool calls &amp; live tests** |
| **Anti-Hallucination & Quality Gates** | Unbounded outputs with inconsistent structure | Enforces **4-tier evidence separation, strict output specs &amp; 5D pre-delivery checks** |
| **Intent Mode Separation** | Often conflates *"do the task"* with *"write me a prompt"* | Explicitly splits **Mode A (Direct Execution)** from **Mode B (Reusable Prompt Delivery)** |

- **Layer 1 · Skill Router ([`SKILL.md`](.agents/skills/prompt-architect/SKILL.md))**: Enforces the 4-stage cognitive loop (*Recognize → Retrieve → Enrich & Adapt → Execute & Verify*) and global 16-domain routing.
- **Layer 2 · Knowledge Core ([`frameworks/INDEX.md`](.agents/skills/prompt-architect/frameworks/INDEX.md))**: **16 distilled domain frameworks** paired with **6 cross-domain engineering standards** (`standards/`).
- **Layer 3 · Reference Vault ([`examples/INDEX.md`](.agents/skills/prompt-architect/examples/INDEX.md))**: **186 curated original examples** preserved with source attribution and opened selectively (1–2 files) only when concrete formatting templates or domain idioms are needed.

---

<a id="workflow"></a>

## 🔄 Core 4-Stage Cognitive Loop

Whenever an agent receives a coding, analysis, writing, research, product, or multimedia request, it runs through this deterministic loop:

```mermaid
flowchart LR
    S1["1. Recognize &amp; Scope<br/>Detect Mode A/B · Route Domain"] --> S2["2. Retrieve Framework<br/>Load 1 Framework + Standards"]
    S2 -. On-Demand 1-2 Files .-> EX["186 Curated Examples<br/>(examples/)"]
    S2 --> S3["3. Think, Enrich &amp; Adapt<br/>Inject Workspace Context · Prune Noise"]
    S3 --> S4{"4. Delivery Mode"}
    S4 -- "Mode A: Direct Execution" --> MA["Run Tools &amp; Local Checks<br/>Pass 5D Eval Gate"]
    S4 -- "Mode B: Prompt Delivery" --> MB["Deliver Self-Contained Prompt<br/>With {{variables}} · No Overreach"]

    classDef stepNode fill:#0F172A,stroke:#38BDF8,stroke-width:1.5px,color:#F8FAFC
    classDef gateNode fill:#1E1B4B,stroke:#818CF8,stroke-width:1.5px,color:#F8FAFC
    classDef outA fill:#064E3B,stroke:#34D399,stroke-width:1.5px,color:#ECFDF5
    classDef outB fill:#451A03,stroke:#F59E0B,stroke-width:1.5px,color:#FEF3C7
    classDef exNode fill:#1E293B,stroke:#64748B,stroke-width:1px,stroke-dasharray:4 4,color:#CBD5E1

    class S1,S2,S3 stepNode
    class S4 gateNode
    class MA outA
    class MB outB
    class EX exNode
```

| Stage | Core Actions | Engineering Guardrails |
| :--- | :--- | :--- |
| **Step 1 · Recognize & Scope** | Classify **Mode A (Execute)** vs. **Mode B (Prompt)** and pick 1 primary domain | Cross-cutting tasks add at most 1 secondary domain or 1–2 standards; never bulk-load everything |
| **Step 2 · Retrieve Framework** | Load the single matched [`frameworks/<category>.md`](.agents/skills/prompt-architect/frameworks/INDEX.md) | Inspect `examples/` selectively only when a specific XML, `.mdc`, or layout template is needed |
| **Step 3 · Enrich & Adapt** | Inject real workspace context (`package.json`, source files, logs) and upgrade chat phrasing to tool calls | **Never copy raw prompts verbatim**; ask 1–3 concise clarifying questions before proceeding on conflicts or high-risk steps |
| **Step 4 · Execute & Verify** | Mode A runs real local checks; Mode B outputs a copy-ready template block | Mandatory final pass against [`eval-rubric-checklist.md`](.agents/skills/prompt-architect/frameworks/standards/eval-rubric-checklist.md) |

---

<a id="quick-start"></a>

## 🚀 Quick Start

> [!TIP]
> Agents supporting `.agents/skills/` auto-discovery (**Codex, Claude Code, Antigravity, Cursor**) automatically recognize `$prompt-architect` when opening any repository containing `.agents/skills/prompt-architect/`. No plugins, build steps, or dependencies required.

### Option 1: Use Directly in This Repository
```bash
git clone https://github.com/rsmlx/Prompt-Architect.git
cd Prompt-Architect
# Open this folder in Codex / Claude Code / Antigravity to activate prompt-architect
```

### Option 2: Add to Any Existing Project
```bash
# Replace <YOUR_PROJECT> with your target repository path
mkdir -p <YOUR_PROJECT>/.agents/skills
cp -r .agents/skills/prompt-architect <YOUR_PROJECT>/.agents/skills/
```

### Option 3: Global Machine-Level Installation
```bash
# Copy to your global agent skills directory (e.g., ~/.gemini/config/skills/)
mkdir -p ~/.gemini/config/skills
cp -r .agents/skills/prompt-architect ~/.gemini/config/skills/prompt-architect
```

---

<a id="usage-examples"></a>

## 💡 Usage Examples: Mode A vs. Mode B

<table>
  <tr>
    <th width="50%">⚡ Mode A: Direct Execution</th>
    <th width="50%">🧩 Mode B: Reusable Prompt Delivery</th>
  </tr>
  <tr>
    <td valign="top">
      <strong>User Request</strong><br/>
      <code>"Use prompt-architect to run a risk-tiered read-only security &amp; reliability review on this PR diff."</code><br/><br/>
      <strong>Agent Execution Path</strong><br/>
      1. Routes to <strong>Mode A</strong> with <a href=".agents/skills/prompt-architect/frameworks/coding.md"><code>coding</code></a> + <a href=".agents/skills/prompt-architect/frameworks/standards/reasoning-verification.md"><code>reasoning-verification</code></a>.<br/>
      2. Reads actual repository diffs and files directly instead of asking the user to paste code.<br/>
      3. Outputs severity-ranked findings with exact file/line references, verification steps, and 5D gate validation.
    </td>
    <td valign="top">
      <strong>User Request</strong><br/>
      <code>"Use prompt-architect to craft a reusable Midjourney / Flux prompt template for a tech product Bento infographic."</code><br/><br/>
      <strong>Agent Execution Path</strong><br/>
      1. Routes to <strong>Mode B</strong> with <a href=".agents/skills/prompt-architect/frameworks/image.md"><code>image</code></a> + <a href=".agents/skills/prompt-architect/frameworks/standards/prompt-frameworks.md"><code>prompt-frameworks</code></a>.<br/>
      2. Pulls Bento Grid structural cues from <code>examples/image/</code> and adapts aspect ratio, lighting, and copy-safe negative space.<br/>
      3. Delivers a self-contained English prompt block with explicit <code>{{variables}}</code> and missing-input markers — <strong>without running downstream tasks</strong>.
    </td>
  </tr>
</table>

---

<a id="domain-frameworks"></a>

## 🧭 16 Domain Frameworks & Curated Vault

All **16 domains** and **186 curated examples** organized across four macro pillars:

<div align="center">
  <img src="assets/four-pillars.png" alt="Prompt-Architect Four Macro Pillars" width="94%" />
</div>

### 1. Engineering & Agents (45 Examples)

| Category | Domain Name | Distilled Execution Skeleton | Framework | Examples |
| :--- | :--- | :--- | :---: | :---: |
| `coding` | Software Engineering & Ops | Discover → ADR → TDD loop · 3-step self-iterating debugging · Risk-tiered read-only review | [coding.md](.agents/skills/prompt-architect/frameworks/coding.md) | [20](.agents/skills/prompt-architect/examples/coding/INDEX.md) |
| `cursor-rules` | Coding Standards (Cursor Rules) | Glob-scoped rules · WHY-oriented guidance · Version pitfall guards & anti-overengineering | [cursor-rules.md](.agents/skills/prompt-architect/frameworks/cursor-rules.md) | [14](.agents/skills/prompt-architect/examples/cursor-rules/INDEX.md) |
| `agent` | Single-Agent & System Prompts | Trigger intake → Permission boundaries → Exception recovery → Verification & human handoff | [agent.md](.agents/skills/prompt-architect/frameworks/agent.md) | [8](.agents/skills/prompt-architect/examples/agent/INDEX.md) |
| `multi-agent` | Multi-Agent Orchestration | CPIR 4-role isolation · Write-boundary locks · Handoff contracts & 2-round convergence escalation | [multi-agent.md](.agents/skills/prompt-architect/frameworks/multi-agent.md) | [3](.agents/skills/prompt-architect/examples/multi-agent/INDEX.md) |

### 2. Thinking, Research & Data (45 Examples)

| Category | Domain Name | Distilled Execution Skeleton | Framework | Examples |
| :--- | :--- | :--- | :---: | :---: |
| `thinking` | Deep Thinking & Decisions | Claim evidence auditing & fallacy scanning · Red-team stress testing · DSRP systems thinking | [thinking.md](.agents/skills/prompt-architect/frameworks/thinking.md) | [12](.agents/skills/prompt-architect/examples/thinking/INDEX.md) |
| `research` | Research & Academic Writing | Evidence-based synthesis with 4-tier claim separation · Traceable citations · Thesis pipeline | [research.md](.agents/skills/prompt-architect/frameworks/research.md) | [12](.agents/skills/prompt-architect/examples/research/INDEX.md) |
| `data-analysis` | Data Analysis & Visualization | Metric numerator/denominator audits · Correlation vs. causation bounds · Strict chart source contracts | [data-analysis.md](.agents/skills/prompt-architect/frameworks/data-analysis.md) | [11](.agents/skills/prompt-architect/examples/data-analysis/INDEX.md) |
| `extraction` | Extraction & Summarization | High-density Fabric sectioning · Meeting / Diff / Paper digests · Low-hallucination Schema extraction | [extraction.md](.agents/skills/prompt-architect/frameworks/extraction.md) | [10](.agents/skills/prompt-architect/examples/extraction/INDEX.md) |

### 3. Writing, Product & Growth (54 Examples)

| Category | Domain Name | Distilled Execution Skeleton | Framework | Examples |
| :--- | :--- | :--- | :---: | :---: |
| `writing` | Writing & Editorial Polish | CO-STAR authoring · Factual gap tagging · 3-step exemplar style reverse-engineering | [writing.md](.agents/skills/prompt-architect/frameworks/writing.md) | [14](.agents/skills/prompt-architect/examples/writing/INDEX.md) |
| `product` | Product & Workplace Ops | Requirement decomposition & AC · PRD / User Story · STAR resumes & meeting minutes | [product.md](.agents/skills/prompt-architect/frameworks/product.md) | [15](.agents/skills/prompt-architect/examples/product/INDEX.md) |
| `marketing` | Marketing & Growth Ops | Feature-to-benefit translation · Platform-native hooks · GEO generative citation optimization | [marketing.md](.agents/skills/prompt-architect/frameworks/marketing.md) | [11](.agents/skills/prompt-architect/examples/marketing/INDEX.md) |
| `learning` | Tutoring & Bilingual Translation | Feynman intuition · Single-step Socratic probing · Cornell / SQ3R notes & spaced flashcards | [learning.md](.agents/skills/prompt-architect/frameworks/learning.md) | [14](.agents/skills/prompt-architect/examples/learning/INDEX.md) |

### 4. Meta-Prompt, Multimedia & Lifestyle (42 Examples)

| Category | Domain Name | Distilled Execution Skeleton | Framework | Examples |
| :--- | :--- | :--- | :---: | :---: |
| `meta-prompt` | Meta-Prompt Engineering | 5-step prompt diagnosis & refactoring · Text/image decompilation · Cross-model & Skill conversion | [meta-prompt.md](.agents/skills/prompt-architect/frameworks/meta-prompt.md) | [13](.agents/skills/prompt-architect/examples/meta-prompt/INDEX.md) |
| `image` | Image & Visual Design | 6-element natural-language visual formula · Reference anchoring · Bento & Draw.io diagrams | [image.md](.agents/skills/prompt-architect/frameworks/image.md) | [12](.agents/skills/prompt-architect/examples/image/INDEX.md) |
| `video` | Video & Storyboarding | Global visual anchors · Strictly additive shot timelines · I2V motion & 3-second spoken hooks | [video.md](.agents/skills/prompt-architect/frameworks/video.md) | [9](.agents/skills/prompt-architect/examples/video/INDEX.md) |
| `lifestyle` | Lifestyle, Health & Creative | Personal constraint intake first · Multi-track daily scheduling · Professional boundary disclaimers | [lifestyle.md](.agents/skills/prompt-architect/frameworks/lifestyle.md) | [8](.agents/skills/prompt-architect/examples/lifestyle/INDEX.md) |

> Master Indexes: [frameworks/INDEX.md](.agents/skills/prompt-architect/frameworks/INDEX.md) · [examples/INDEX.md](.agents/skills/prompt-architect/examples/INDEX.md)

---

<a id="engineering-standards"></a>

## 📐 6 Cross-Domain Engineering Standards

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4>1. <a href=".agents/skills/prompt-architect/frameworks/standards/prompt-frameworks.md">Prompt Framework Selection</a></h4>
      <code>prompt-frameworks.md</code><br/><br/>
      <strong>Scope</strong>: Side-by-side selection &amp; skeletons for CO-STAR, RTF, RISEN, CRISPE, LangGPT, Fabric, and Anthropic XML.<br/>
      <strong>When to Load</strong>: Building, refactoring, or comparing prompt architectures from scratch.
    </td>
    <td width="33.3%" valign="top">
      <h4>2. <a href=".agents/skills/prompt-architect/frameworks/standards/agent-context-engineering.md">Agent Context Engineering</a></h4>
      <code>agent-context-engineering.md</code><br/><br/>
      <strong>Scope</strong>: Read-before-edit discipline, progressive disclosure, edit boundaries, and upgrading chat prompts into tool actions.<br/>
      <strong>When to Load</strong>: Any task reading/writing files, running commands, or chaining tool calls.
    </td>
    <td width="33.3%" valign="top">
      <h4>3. <a href=".agents/skills/prompt-architect/frameworks/standards/reasoning-verification.md">Reasoning &amp; Verification</a></h4>
      <code>reasoning-verification.md</code><br/><br/>
      <strong>Scope</strong>: CoT, ToT, ReAct, Red-Teaming, DSRP, 4-tier evidence separation, and zero fabricated citations.<br/>
      <strong>When to Load</strong>: Architectural trade-offs, deep research, logic audits, and threat modeling.
    </td>
  </tr>
  <tr>
    <td width="33.3%" valign="top">
      <h4>4. <a href=".agents/skills/prompt-architect/frameworks/standards/structured-output-spec.md">Structured Output Contracts</a></h4>
      <code>structured-output-spec.md</code><br/><br/>
      <strong>Scope</strong>: Strict JSON/YAML schemas, table hygiene, Mermaid, Draw.io XML, Excalidraw, and code review report specs.<br/>
      <strong>When to Load</strong>: Downstream machine parsing, diagram generation, or standardized deliverables.
    </td>
    <td width="33.3%" valign="top">
      <h4>5. <a href=".agents/skills/prompt-architect/frameworks/standards/eval-rubric-checklist.md">5D Pre-Delivery Eval Gate</a></h4>
      <code>eval-rubric-checklist.md</code><br/><br/>
      <strong>Scope</strong>: Fast 10-second verification scorecard across Goal Alignment, Factual Fidelity, Consistency, Conciseness, and Verifiability.<br/>
      <strong>When to Load</strong>: Before finalizing any complex deliverable or custom prompt.
    </td>
    <td width="33.3%" valign="top">
      <h4>6. <a href=".agents/skills/prompt-architect/frameworks/standards/skill-and-rules-authoring.md">Skill &amp; Rules Authoring</a></h4>
      <code>skill-and-rules-authoring.md</code><br/><br/>
      <strong>Scope</strong>: Authoring patterns for <code>SKILL.md</code>, <code>AGENTS.md</code>, <code>.cursorrules</code> / <code>.mdc</code>, plus Prompt ↔ Skill conversion.<br/>
      <strong>When to Load</strong>: Packaging team workflows, authoring skills, or defining repo rules.
    </td>
  </tr>
</table>

---

<a id="structure"></a>

## 🗂️ Repository Structure & Extending

```text
Prompt-Architect/
├── assets/                                     # Showcase visual assets (1280×720 PNGs)
├── README.md                                   # Chinese flagship showcase
├── README_EN.md                                # English showcase (current page)
├── LICENSE                                     # Apache-2.0 License
└── .agents/skills/prompt-architect/
    ├── SKILL.md                                # Master skill: 4-stage loop + 16-domain router + 6 standards
    ├── frameworks/
    │   ├── INDEX.md                            # Single-page master index for frameworks & standards
    │   ├── standards/                          # 6 cross-domain agent engineering specs
    │   └── <category>.md                       # 16 distilled domain execution frameworks
    ├── examples/
    │   ├── INDEX.md                            # Curated vault index (186 examples)
    │   ├── _TEMPLATE.md                        # Standardized example card template
    │   └── <category>/                         # 16 example categories (each with its own INDEX.md)
    └── references/                             # Original V1 domain authoring reference guides (8 files)
```

- **Adding Examples**: Save new entries under `examples/<category>/<slug>.md` following [`examples/_TEMPLATE.md`](.agents/skills/prompt-architect/examples/_TEMPLATE.md), and update both the category `INDEX.md` and [`examples/INDEX.md`](.agents/skills/prompt-architect/examples/INDEX.md).
- **Refining Rules**: Distill recurring patterns or anti-patterns directly into the corresponding [`frameworks/<category>.md`](.agents/skills/prompt-architect/frameworks/INDEX.md), consulting [`references/`](.agents/skills/prompt-architect/references/writing.md) when designing cross-domain templates.

---

<a id="credits"></a>

## 🙏 Upstream Sources & Open-Source Licenses

All **186** curated examples originate from the verified open-source repositories and official engineering guides below:

<details>
<summary><strong>Click to expand all 13 verified upstream sources &amp; licenses (186 examples total)</strong></summary>

<br/>

| Upstream Repository / Official Guide | Curated Count | License |
| :--- | ---: | :---: |
| [AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) | 40 | `CC0-1.0` |
| [danielmiessler/Fabric](https://github.com/danielmiessler/Fabric) | 38 | `MIT` |
| [xstongxue/best-prompts](https://github.com/xstongxue/best-prompts) | 34 | `Apache-2.0` |
| [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | 17 | `CC0-1.0` |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 16 | `CC0-1.0` |
| [yaojingang/yao-open-prompts](https://github.com/yaojingang/yao-open-prompts) | 15 | `CC-BY-4.0` |
| `promptbetter` built-in starter prompts | 8 | `Apache-2.0` |
| [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) | 4 | `CC-BY-4.0` |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 3 | `MIT` |
| [langgptai/LangGPT](https://github.com/langgptai/LangGPT) | 2 | `Apache-2.0` |
| [rockbenben/ChatGPT-Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut) | 1 | `MIT` |
| [mustvlad/ChatGPT-System-Prompts](https://github.com/mustvlad/ChatGPT-System-Prompts) | 1 | `MIT` |
| Anthropic / OpenAI / Google Gemini Official Engineering Guides | 7 | `Official Docs` |

</details>

<br/>

<div align="center">

Released under the <a href="LICENSE"><strong>Apache License 2.0</strong></a> · Curated original examples retain their respective upstream licenses and full attributions

<br/>

<a href="#top">⬆ Back to Top</a>

</div>
