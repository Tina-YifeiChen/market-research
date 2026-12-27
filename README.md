# Market Research | 科学市场调查 Skill

面向实际市场研究、用户研究与社会科学调查的 AI Agent Skill。它不是考试资料，而是一套帮助研究者从零提出问题、科学收集证据、分析数据并形成可执行决策的工作流。

## 完整工作流

| 阶段 | 产出 |
| --- | --- |
| 计划与设计 | 研究简报、文献证据表、研究假设、问题—变量—方法矩阵 |
| 测量与抽样 | 可发放问卷、深访或观察提纲、抽样与样本量计划、预测试 |
| 数据收集与分析 | 质量控制、数据字典、清洗日志、统计与定性分析、可复现结果 |
| 报告与行动 | 科学结论、局限、经营建议、优先级、后续验证计划 |

可用于需求验证、市场规模、竞争研究、价格测试、客户满意度、市场细分、A/B实验，以及跨角色、跨机构的社会调查。

## 使用

将仓库作为名为 market-research 的 Skill 目录导入支持 Agent Skills 的客户端，保留文件相对位置；具体安装方式因客户端而异。也可以直接提供 SKILL.md 和对应专题文件，要求 AI 遵循工作流。

示例：

> 使用 market-research，指导我从零完成一项科学调查。先说明研究目的、关键变量、已有证据、适合的方法和必要材料，再帮助我完成研究方案、问卷、科学的样本规划、预测试、数据分析和报告。所有结论必须由真实证据支持，允许数据否定我的直观判断。

> 使用 market-research，检查我的问卷和抽样方案是否科学，并告诉我现在可以做什么、不能声称什么，以及怎样降低偏差。

## 技能文件

- [SKILL.md](SKILL.md)：四阶段、八关口、任务路由和科学边界。
- [design.md](design.md)：研究问题、文献、研究设计与商业应用。
- [instruments.md](instruments.md)：测量、问卷、访谈、预测试与效度。
- [sampling.md](sampling.md)：总体、抽样框、全国/重点城市、样本量与数据治理。
- [analysis.md](analysis.md)：统计方法、SPSS读表、定性分析与研究报告。
- [templates.md](templates.md)：可复用研究方案、数据表和验收清单。

## 原则与限制

不能用大量便利样本声称全国代表性；不能诱导出想要的结果；不能编造数据或结论。涉及真实研究参与者须核实授权、伦理审查与数据保护要求。仅提供研究方法和实施指导，不代替机构审批或行业专门验证。参考 AAPOR 与 Pew Research Center 的公开方法学指导，具体来源在专题中注明。

## English overview

An agent skill for evidence-based market, user and social research. It guides problem definition, research design, questionnaire development, sampling, piloting, fieldwork, data quality, quantitative and qualitative analysis, reporting and decision-making. It distinguishes preferences from behavior, convenience samples from defensible population inference, and statistical evidence from causal or commercial conclusions.
