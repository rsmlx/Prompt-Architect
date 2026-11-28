# 写作与文本改写框架 (`writing`)

## 定位与触发信号

- **触发信号**：文档撰写、报告与周报整理、文章润色与结构改写、公众号/长文创作、风格提取与仿写、演讲稿打磨、去掉翻译腔或公文/产品介绍撰写。
- **配合规范**：[`prompt-frameworks.md`](standards/prompt-frameworks.md)（CO-STAR 要素） · 若涉及学术论文全流程，跳转 [`research.md`](research.md)；若侧重营销引流，叠加 [`marketing.md`](marketing.md)。

## 核心框架骨架

### 骨架 1：CO-STAR 受众导向写作与事实保真改写（源自 `rewrite-and-polish` & `doc-*`）

```text
- Context & Source：输入原始素材/草稿；明确“只基于已有事实”，缺日期/数据/结论标为 [待补充]。
- Objective & Audience：写清给谁看（管理层/用户/技术同行）、发布渠道及希望读者采取的行动。
- Style & Tone：设定文风（如克制客观 / 对话感 / 干练汇报），删除空洞修饰词（“赋能”“抓手”等正确废话）。
- Structure Template：给出固定分段骨架（如 周报：本周完成[含产出与指标] -> 问题与阻塞 -> 下周计划）。
```

### 骨架 2：三步风格逆向提取与仿写（源自 `wechat-article-write-prompt-1`）

```text
Step 1（解构样本）：从 1-3 篇范文中提炼「标题钩子 -> 开篇切入 -> 段落节奏 -> 金句与口癖 -> 结尾收口」。
Step 2（抽离规则包）：形成可执行的风格禁忌清单（句长上限、禁用套话、过渡方式）。
Step 3（注入新主题成稿）：按规则包写作新主题，只学结构与语气，不抄袭范文原句与案例。
```

## 思考、补充与适配清单

1. **先锁定“渠道 + 读者 + 核心信息”**：同一份工作记录，发给老板的周报强调“结果与风险”，发给客户的公告强调“影响范围与操作指引”，发公众号强调“痛点钩子与可读性”。
2. **读取工作区现成材料**：若仓库内已有草稿、commit 记录、会议笔记或历史文档，直接读取后整合，不必让用户手动复制粘贴。
3. **仅在影响结构时追问**：若受众或渠道完全未定导致结构南辕北辙，问 1–2 个简洁问题；其余语气、小标题层级用清晰中性默认直接成稿。
4. **中文写作去 AI 味**：把对称排比套话（“不仅……而且……总而言之……”）替换为具体事实、数字、短句和明确动作主语。

## 硬性约束与反模式

- **严禁篡改事实或捏造数据**：改写时所有指标、时间、结论必须忠于原文；缺失处用 `[待补充]` 标明。
- **严禁输出“正确的废话”**：删掉空洞铺垫和总结陈词，每段尽量只传达一个核心观点。
- **禁止附带多余修改解释**：除非用户明确要求复盘对比，否则直接交付可发布成稿。

## 输出规范与自检门禁

- **交付物**：可直接复制发送/发布的完整成稿（如有缺失信息用 `[待补充]` 标出）；若用户要求多标题备选，提供 3 个不同切入角度的标题。
- **自检门禁**：① 是否直接面向目标读者？② 原文核心数字与事实是否全部保留？③ 是否清除了空泛 AI 套话与翻译腔？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 文本润色与结构改写 | 严格保留事实、缺失项标 `[待补充]`、按读者重组结构 | [rewrite-and-polish.md](../examples/writing/rewrite-and-polish.md) |
| 周报撰写 | 模块化“动作+结果+数据”周报模板，拒绝流水账 | [doc-weekly-report-prompt.md](../examples/writing/doc-weekly-report-prompt.md) |
| 工作总结 / 复盘 | 背景目标 -> 核心产出 -> 问题反思 -> 改进闭环结构 | [doc-summary-report-prompt.md](../examples/writing/doc-summary-report-prompt.md) |
| 项目/产品/个人介绍 | 10 秒看懂“是什么/解决什么/为什么选它”结构 | [doc-introduction-prompt.md](../examples/writing/doc-introduction-prompt.md) |
| 公众号写作：风格提取 | 从样本文章逆向抽离结构、修辞与禁忌生成风格包 | [wechat-article-write-prompt-1.md](../examples/writing/wechat-article-write-prompt-1.md) |
| 爆款文章改写器 | 3 秒开头抓人、拆短长句、删废话、提炼金句 | [viral-article-rewriter.md](../examples/writing/viral-article-rewriter.md) |
| 优化写作 (Improve Writing) | 英文写作流畅度、清晰度与结构化润色（保留原声） | [fabric-improve-writing.md](../examples/writing/fabric-improve-writing.md) |

> 查看本类全部 14 条精选案例：[examples/writing/INDEX.md](../examples/writing/INDEX.md)
