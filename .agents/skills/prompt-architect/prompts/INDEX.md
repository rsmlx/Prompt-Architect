# 提示词总索引 (Prompt Index)

> **智能体检索协议**：先读本索引表按「分类 / 适用场景 / 检索关键词」匹配条目，再**只读取**命中的提示词文件并替换 `{{变量}}`。
> **新增规则**：复制 [`_TEMPLATE.md`](_TEMPLATE.md) 到对应分类目录 `<category>/<slug>.md`，并在下方索引表追加一行即可。

## 全部提示词目录

| 分类 | 提示词名称 | 适用场景 | 检索关键词 (Tags) | 关键变量 |
| --- | --- | --- | --- | --- |
| writing | [文本润色与结构改写](writing/rewrite-and-polish.md) | 保留核心事实的前提下改写结构、润色语气或压缩篇幅 | 写作, 润色, 改写, 排版, writing, rewrite, polish | `source_text`, `audience`, `tone`, `constraints` |
| coding | [代码审查（按风险分级）](coding/code-review.md) | 对 PR 或模块执行只读代码审查并按风险给出定位与修复建议 | 代码审查, code review, PR, bug, 安全, 架构, coding | `scope`, `focus` |
| agent | [仓库持续维护 Agent](agent/repo-maintenance-agent.md) | 长期维护现有代码库，按单次需求小步改动并执行本地验证 | agent, 仓库维护, 持续迭代, 工程助手, automation, maintenance | `tech_stack`, `language`, `check_commands`, `permission_boundaries` |
| multi-agent | [规划-实现-审查多角色协作](multi-agent/plan-implement-review.md) | 多角色拆解协作，明确编辑边界、交接清单与冲突收口规则 | 多智能体, multi-agent, 协作, 分工, 交接, workflow | `goal`, `shared_artifact`, `acceptance_criteria` |
| research | [多源资料调研与对比综述](research/evidence-synthesis.md) | 基于多源资料做横向对比综述，要求可验证引用与缺口标注 | 调研, 文献综述, 对比分析, research, synthesis, citation | `topic`, `time_range`, `sources`, `output_format` |
| data-analysis | [数据指标计算与异常诊断](data-analysis/metric-diagnostic.md) | 可复现指标口径计算、周期对比与异常波动排查 | 数据分析, 指标, 异动分析, SQL, BI, data-analysis, metrics | `question`, `dataset`, `metrics`, `comparison_baseline` |
| image | [结构化生图提示词模板](image/visual-brief.md) | 组织主题、构图留白、光影配色与风格的自然语言生图提示词 | 生图, 绘图, 视觉设计, 海报, image, Midjourney, photography | `subject`, `purpose`, `style`, `aspect_ratio`, `composition_notes` |
| video | [分镜脚本与视频生成提示词](video/shot-sequence.md) | 设计带时间轴、视觉锚点、景别运镜和音频规划的视频提示词 | 视频, 分镜, 脚本, 运镜, video, storyboard, Sora | `story`, `duration`, `visual_anchor`, `aspect_ratio`, `audio_notes` |

## 分类目录

当前默认提供 8 个基础分类目录，新增提示词时可直接放入对应目录，或随时新建小写的自定义分类目录：

- `writing`：文本创作、润色、改写与格式化
- `coding`：代码实现、重构、排错与只读审查
- `agent`：单智能体持续工作流与自动化指令
- `multi-agent`：多角色分工、交接契约与并行协作
- `research`：多源信息调研、文献综述与证据对比
- `data-analysis`：指标定义、SQL/分析流程与异动诊断
- `image`：静态图像生成与视觉版面设计
- `video`：视频分镜时间轴与动态画面提示词
