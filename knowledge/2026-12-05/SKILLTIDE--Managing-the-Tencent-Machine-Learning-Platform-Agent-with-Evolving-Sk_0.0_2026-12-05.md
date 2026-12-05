# SKILLTIDE: Managing the Tencent Machine Learning Platform Agent with Evolving Skills

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-05  
**来源：** rss  

## 项目描述
arXiv:2612.04441v1 Announce Type: new Abstract: At Tencent, a large language model (LLM) agent automates training, evaluation, and deployment workflows on an enterprise machine learning (ML) platform. Its skills encode reusable task procedures, which must continually adapt to evolving tools, resources, and user requirements in production. Existing skill optimization methods assume clean task cases, directly actionable feedback, and a fixed evaluation set, none of which production provides. In this paper, we present SkillTide, which manages this platform agent by evolving its skills from production feedback. To address fragmented and unlabeled feedback, we use evidence-based case construction, which recovers task boundaries from multi-turn sessions and judges task completion from the execution records that confirm the requested outcome. To address unscoped skill edits, we use governed skill evolution, which standardizes skill structure, attributes each discrepancy to its cause, and applies localized corrections to skill specifications and code. To address evaluation sets that decay and cannot be replayed, we use continual evaluation, which replays read-only tasks against refreshed resources, simulates state-changing tasks from execution history, and checks regressions against historical behavior. Post-release executions then supply cases for the next round, forming a data flywheel. In a six-month deployment serving 1,277 monthly active users across 30 teams, tasks with skill-related deficiencies fall from 15.29% to 3.05% over the latest three months. Over the same period, the share of tasks handled without any deficiency rises from 68.75% to 89.19% within six weeks and stays above 87%. In a one-week comparison involving ten engineers, SkillTide reduces mean repair effort by 89.8%, with production-confirmed repair rates above 97%.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.04441
