# Market Research — 科学市场调查 AI Skill

**An evidence-first Agent Skill for market research, survey methodology, consumer insights, UX research and social science research.**

从研究问题到科学结论的一站式 AI 调研助手。面向创业者、产品经理、市场分析师、研究人员和学生，帮助你设计真正可执行、可检验、可复现的调查，而不是只有一份 AI 生成的问卷。

[快速开始 / Quick start](#quick-start) · [功能 / Capabilities](#capabilities) · [示例 / Examples](#examples) · [科学原则 / Integrity](#integrity)

## 为什么需要它？ / Why this skill?

普通 AI 往往直接生成问卷，却没有明确研究对象、抽样框、变量定义和分析计划。本 Skill 将研究设计、测量、抽样、现场执行、分析和报告放在一个连贯流程内，在每一步说明**需要什么材料、为什么做、具体怎么做、完成标准是什么**。既适合零基础学习者，也能审核已有调研方案。

Instead of jumping straight to survey questions, this skill turns an ambiguous decision into a defensible research plan with explicit sampling and measurement choices, quality checks, appropriate statistical methods, and evidence-based recommendations. It can challenge an initial hypothesis rather than merely confirm it.

<a id="quick-start"></a>
## 快速开始 / Quick start

### 支持 Agent Skills 的 AI / Agent Skills clients

下载或克隆完整仓库。保持 SKILL.md 和五份专题文件的相对位置。安装方式因客户端而异，请参照客户端官方说明。

以 Codex 为例，在尚未安装同名技能的情况下，可将其放入个人技能目录：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/Tina-YifeiChen/market-research.git ~/.agents/skills/market-research
```

在新会话中输入：

> Use $market-research to help me plan a scientifically defensible survey. Begin with the research problem and identify the evidence needed before drafting questions.

项目级使用可将目录置于项目的 .agents/skills/market-research，不覆盖已有同名技能。参考 [Codex skills 官方文档](https://developers.openai.com/codex/skills/)。

### 普通 AI 对话 / Other AI assistants

将仓库链接交给支持网页或 GitHub 读取的 AI：

> 请阅读 https://github.com/Tina-YifeiChen/market-research 中的 SKILL.md 和它指向的参考文件，按照科学调查工作流指导我完成以下研究：[你的研究问题]。先确认研究目的与可行性，不要直接生成问卷。

若 AI 无法读取 GitHub，下载仓库的六份技能 Markdown 文件并上传。并非所有 AI 都会自动识别仓库或安装外部 Skill，需明确要求读取文件。

<a id="capabilities"></a>
## 功能与交付物 / Capabilities

| 阶段 / Stage | 交付物 / Deliverables |
| --- | --- |
| 问题界定 / Problem framing | 区分决策问题、研究问题、假设、事实，明确所需证据 |
| 文献与设计 / Research design | 文献检索计划、证据表、探索性/描述性/因果设计、变量矩阵 |
| 工具设计 / Instruments | 问卷、李克特量表、访谈、观察、测量信效度、编码与跳题 |
| 抽样及样本量 / Sampling | 目标总体、抽样框、概率与非概率抽样、统计功效、外推边界 |
| 数据收集 / Fieldwork | 预测试、招募、质量控制、伦理核查、隐私保护 |
| 数据处理 / Data preparation | 数据字典、缺失与异常处理、权重、清洗日志 |
| 分析 / Analysis | 描述统计、交叉表、卡方、t 检验、ANOVA、相关、回归、因子、聚类；定性主题分析 |
| 报告 / Reporting | 效应大小、置信区间、研究局限、商业建议与后续验证 |

## 适用对象 / Who should use it?

- **创业者和产品经理 / Founders & product teams：** 需求验证、产品定位、付费意愿、定价、留存、A/B 测试。
- **市场及商业分析师 / Marketing & business analysts：** 竞品研究、市场规模、市场细分、满意度、购买决策、渠道及品牌洞察。
- **研究者和学生 / Researchers & students：** 文献、问卷、研究假设、抽样、统计、多利益相关者调查、科学报告。
- **已有项目 / Existing projects：** 审核研究设计、修正诱导性题目、识别偏差、判断数据支持什么结论。

<a id="examples"></a>
## 示例提示词 / Example prompts

**创业需求验证 / Startup validation**

> 使用 market-research，验证一项新订阅产品是否存在真实需求。我只有三个城市的校园招募渠道。请设计访谈、问卷和付费意愿验证实验，说明全国外推边界以及真实转化的测量方法。

**全国或重点城市调查 / Population or multi-city survey**

> Use $market-research to design a multi-city survey. Identify the target population, feasible sampling frames, sample-size assumptions, recruitment risks, pilot plan, and limits of generalization.

**问卷质量审查 / Questionnaire audit**

> 使用 market-research 审查我上传的问卷，逐题检查构念、措辞、选项、量表、跳题、信效度及研究目标匹配程度，并提供修订稿和预测试计划。

**数据分析与报告 / Analysis and reporting**

> Use $market-research to evaluate my survey data and codebook. Select suitable methods, distinguish statistical significance from practical importance, report uncertainty and limitations, and draft an evidence-based research report. Do not invent observations or results.

## 文件结构 / Skill files

| 文件 / File | 内容 / Contents |
| --- | --- |
| [SKILL.md](SKILL.md) | Entry point: 核心工作流、八个关口、任务路由、科学边界 |
| [design.md](design.md) | Research design, literature review, market sizing, competition, experimentation |
| [instruments.md](instruments.md) | Questionnaire design, interviews, operationalization, reliability and validity |
| [sampling.md](sampling.md) | Sampling frames, sample size, power, fieldwork, quality and ethics |
| [analysis.md](analysis.md) | Statistical method selection, SPSS interpretation, qualitative coding and reporting |
| [templates.md](templates.md) | Project brief, survey plan, codebook, analysis matrix, logs, quality checklist |

<a id="integrity"></a>
## 科学原则 / Research integrity

- **Evidence before conclusions** — 初始判断可以被数据否定，不编造数据、伪造来源或只报告有利结果。
- **Representativeness is not sample size** — 大样本不自动消除选择偏差，便利样本不能自动代表全国。
- **Measure what you mean** — 区分态度、意愿、真实行为、制度与制度执行。
- **Significance is not causation or value** — 统计显著不等于因果或商业价值；报告效应大小、区间和适用边界。
- **Respect participants** — 核实授权、知情同意、伦理审查和隐私保护，不擅自公开个人数据。
- **Transparent and reproducible** — 披露抽样、测量、数据处理与分析选择，保留可复核记录。

## 方法学参考 / Methodological references

- [AAPOR — Best Practices for Survey Research](https://aapor.org/standards-and-ethics/best-practices/)
- [Pew Research Center — Writing Survey Questions](https://www.pewresearch.org/writing-survey-questions/)

具体专题的经验阈值应根据研究情境与原始来源验证。

## 项目状态 / Project status

v1.0 已完成技能格式检查及模拟商业案例测试，尚未经过真实全国性调查的完整实地验证，未内置自动功效计算脚本。提供研究方法指导，不替代机构伦理审批、专业统计复核或实际数据采集。当前未指定开源许可证。

## 相关项目 / Related project

[Open Book Exam](https://github.com/Tina-YifeiChen/open-book-exam) — 将大学课程转化为清晰的知识手册、逐题精讲及开卷速查索引的 AI Skill。

**Search keywords:** agent skills, AI research assistant, market research, market analysis, survey research, survey design, questionnaire design, sampling, consumer insights, user research, research methodology, business analytics, social science, SPSS, statistical analysis, qualitative research, scientific market research, 科学市场调查, 问卷设计, 抽样设计, 市场调研, 用户研究, 商业分析, 社会科学研究, 统计数据分析。
