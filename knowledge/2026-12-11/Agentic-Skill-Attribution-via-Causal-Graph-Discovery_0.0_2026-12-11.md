# Agentic Skill Attribution via Causal Graph Discovery

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-11  
**来源：** rss  

## 项目描述
arXiv:2612.15898v1 Announce Type: new Abstract: As large language model (LLM) agents are deployed in increasingly complex interactive environments, reusable skill documents have emerged as a modular way to store procedural knowledge. These documents can be incorporated into the agent's input context as needed. However, recent benchmarks reveal that even carefully crafted skill documents can contain redundant or harmful chunks that degrade task performance. This motivates the problem of agentic skill attribution, which asks how individual skill chunks influence task success. To address this problem, this paper proposes Skill Attribution via Causal Discovery (SACD), a framework that recovers the skill-behavior-outcome attribution pathway by modeling agent-environment interactions as a heterogeneous graph over task contexts, skill chunks, agent behaviors, and task success. SACD collects both skill-level and behavior-level interventional data to mitigate confounding in observational rollouts, and adapts differentiable causal discovery to jointly learn the underlying causal structure and mechanisms. The learned model supports two attribution settings: post-hoc diagnosis, which identifies beneficial, harmful, or neutral chunks based on the behaviors promoted within executed trajectories, and pre-hoc prediction, which estimates skill-induced behavior and outcome distributions prior to execution. Across multiple benchmarks, SACD's post-hoc diagnosis enables harmful-chunk removal that improves success rates by 20.3% on average, and neutral-chunk pruning that compresses skill text by 31.5% with negligible performance loss. In pre-hoc settings, SACD also consistently outperforms correlation-based and standard causal discovery baselines in behavior and outcome prediction. These results highlight SACD's potential for interpreting, auditing, and improving agent skill documents.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.15898
