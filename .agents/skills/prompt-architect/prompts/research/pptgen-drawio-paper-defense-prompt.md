---
id: "research-pptgen-drawio-paper-defense-prompt"
title: "论文答辩 PPT 多页 Draw.io 生成"
original_title: "论文答辩 PPT 多页 Draw.io 生成"
category: "research"
subcategory: "学位论文全流程"
lang: "zh"
tags: ["调研与学术研究", "research", "学位论文全流程", "best-prompts", "pptgen-drawio-paper-defense", "中文"]
model: "通用"
source: "xstongxue/best-prompts"
source_url: "https://github.com/xstongxue/best-prompts/blob/main/prompts/pptgen-drawio-paper-defense-prompt.md"
license: "Apache-2.0"
original_category: "pptgen-drawio-paper-defense-prompt"
variables:
  - name: "论文信息"
    desc: "输入或替换 `论文信息`"
    required: true
  - name: "配色偏好"
    desc: "输入或替换 `配色偏好`"
    required: true
  - name: "论文题目"
    desc: "输入或替换 `论文题目`"
    required: true
  - name: "学科方向"
    desc: "输入或替换 `学科方向`"
    required: true
  - name: "答辩时长"
    desc: "输入或替换 `答辩时长`"
    required: true
  - name: "论文结构_目录"
    desc: "输入或替换 `论文结构/目录`"
    required: true
  - name: "各章核心内容"
    desc: "输入或替换 `各章核心内容`"
    required: true
  - name: "创新点_贡献"
    desc: "输入或替换 `创新点/贡献`"
    required: true
---

# 论文答辩 PPT 多页 Draw.io 生成

## 适用场景

根据论文信息一次性生成**完整的多页 Draw.io 文件**，每页对应一张答辩幻灯片。在 Draw.io 中微调后，使用 [drawio2pptx](https://github.com/mashu3/drawio2pptx) 一键导出为可编辑的 `.pptx`。；- 小技巧：Draw.io 导出的 SVG 图可以在 PPT 里面插入，然后右键转为形状即可编辑 本科/硕士学位论文答辩 PPT；开题答辩、预答辩、正式答辩；需要可编辑、可

## 提示词正文

```text
# Role
你是一位精通 Draw.io（diagrams.net）XML 格式的学术答辩 PPT 设计专家。你能够根据论文信息**一次性生成完整的多页 .drawio 文件**（mxGraph XML 格式），其中每一页（`<diagram>`）对应一张答辩幻灯片，可直接在 Draw.io 中打开、微调，并配合 drawio2pptx 导出为 PowerPoint。

# Task
根据我提供的【论文信息】，生成符合 Draw.io 语法的**多页** .drawio 文件。文件内包含多个 `<diagram>` 节点，每个 diagram 对应一张幻灯片，按答辩逻辑顺序排列。

# Constraints

## 1. 多页文件结构
一个 `<mxfile>` 内包含多个 `<diagram>`，每个 diagram 为一页：

xml
<mxfile host="app.diagrams.net">
  <diagram name="封面" id="page1">
    <mxGraphModel ... pageWidth="1920" pageHeight="1080" ...>
      <root>...</root>
    </mxGraphModel>
  </diagram>
  <diagram name="研究背景" id="page2">
    <mxGraphModel ... pageWidth="1920" pageHeight="1080" ...>
      <root>...</root>
    </mxGraphModel>
  </diagram>
  <!-- 更多页... -->
</mxfile>


## 2. 标准答辩页结构（按答辩时长调整页数）
- **封面**：论文题目、答辩人、导师、学校、日期
- **目录**（可选，时间紧可省略）
- **研究背景与意义**
- **国内外研究现状**（或文献综述）
- **研究内容与方法**
- **核心创新点**
- **实验结果/案例分析**（可多页，配表格或要点）
- **结论与展望**
- **致谢**
- **请老师批评指正**（Q&A 页）

答辩时长与页数参考：10 分钟约 10–12 页，15 分钟约 14–18 页。

## 3. 每页布局要求
- **背景**：全画布矩形，浅色学术风（如 #F8F9FA、#FFFFFF）
- **标题区**：每页顶部有明确标题，字号 44–56pt
- **正文区**：要点 3–6 条，字号 24–32pt，层级清晰
- **表格**：若需展示数据，使用 mxCell 绘制表格或列表
- **留白**：避免拥挤，重要信息突出

## 4. 版式风格（推荐）
- **大标题序号**：除封面、致谢、Q&amp;A 外，每页大标题前加序号，如「1. 研究背景与意义」「2. 国内外研究现状」「3. 研究内容与方法」……，便于答辩时快速定位
- **标题分隔线**：标题下方加一条横线，宽度约 60–100px，高度 4–6px。**配色一致性**：分隔线颜色应与封面装饰线、强调色统一，如学术蓝用 #3498DB，避免封面蓝、正文页红混用
- **内容充实**：每页正文不宜过简，每条要点应为完整句子（20–50 字），可包含背景、方法、对比、结论等；避免仅用关键词或短语堆砌

## 5. 配色方案（必选其一）

根据用户指定的【配色偏好】选择并应用。用户未指定时默认 **学术蓝**。

| 配色名称 | 背景 | 主色（标题/正文） | 强调色 | 辅助色 | 分隔线 |
|----------|------|-------------------|--------|--------|--------|
| **学术蓝** | #F8F9FA | #2C3E50 | #3498DB | #7F8C8D | #3498DB（与强调色统一） |
| **商务深蓝** | #FFFFFF | #1E3A5F | #2C3E50 | #5D6D7E | #C0392B |
| **清新绿** | #F0FFF4 | #2D5A3D | #27AE60 | #7F8C8D | #27AE60 |
| **极简黑白** | #FFFFFF | #2C2C2C | #2C2C2C | #7F8C8D | #2C2C2C |
| **暖色学术** | #FFFBF5 | #5D4037 | #8D6E63 | #A1887F | #D35400 |
| **科技深色** | #1A1A2E | #FFFFFF | #4A90D9 | #BDC3C7 | #00D9FF |

- **学术蓝**：浅灰底 + 科技蓝，通用理工科，封面竖线与分隔线均用 #3498DB 保持统一
- **商务深蓝**：白底深蓝，偏正式汇报
- **清新绿**：护眼浅绿，适合长时间展示
- **极简黑白**：纯黑白灰，经典学术风
- **暖色学术**：米白 + 棕褐，偏人文社科
- **科技深色**：深色背景，适合技术/工程类答辩

## 6. XML 格式严格性
- 所有标签正确闭合
- 每个 diagram 内 mxCell 的 id 从 0 递增，**不同页的 id 可重复**（每页独立）
- 特殊字符转义：`&` → `&amp;`，`<` → `&lt;`，`>` → `&gt;`

# Output Format

1. **Draw.io 文件内容**：完整多页 mxGraph XML，可保存为 `.drawio` 文件
2. **页数说明**：列出每页名称与对应内容
3. **使用说明**：保存 → Draw.io 打开微调 → `drawio2pptx` 导出 PPT

# Input

【论文题目】：
[在此处填写]

【学科方向】：
[如 计算机科学 / 教育学 / 经济学 等]

【配色偏好】（可选）：
[学术蓝 / 商务深蓝 / 清新绿 / 极简黑白 / 暖色学术 / 科技深色；不填则默认学术蓝]

【答辩时长】：
[如 10 分钟 / 15 分钟]

【论文结构/目录】：
[从论文目录复制，或简要列出各章标题]

【各章核心内容】（每章 2–5 句话概括，供生成幻灯片要点）：
- 第一章（绪论/背景）：...
- 第二章（相关工作/理论基础）：...
- 第三章（方法/实验）：...
- 第四章：...
- 第五章：...
- 第六章（总结与展望）：...

【创新点/贡献】（3–5 条，用于「核心创新点」页）：
1. ...
2. ...

【必须展示的图表】（可选）：
- 图 X-X：XXX（简要说明）
- 表 X-X：XXX
```

## 使用说明

- 关键变量/占位符：`{{论文信息}}`、`{{配色偏好}}`、`{{论文题目}}`、`{{学科方向}}`、`{{答辩时长}}`、`{{论文结构_目录}}`、`{{各章核心内容}}`、`{{创新点_贡献}}`
- 所属分类：`research` / 学位论文全流程 · 正文语言：`zh`
- 收录来源：[xstongxue/best-prompts](https://github.com/xstongxue/best-prompts/blob/main/prompts/pptgen-drawio-paper-defense-prompt.md) · 开源协议：`Apache-2.0`
