# AutoResearch-SQL: Evaluating LLM Agents for Text-to-SQL Model Improvement

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-30  
**来源：** rss  

## 项目描述
arXiv:2612.41495v1 Announce Type: new Abstract: Improving a text-to-SQL model requires researchers to identify promising methods, test them within a compute budget, and revise their plans as evidence accumulates. Can LLM agents make these decisions effectively? We introduce AutoResearch-SQL to study this process from literature review through model evaluation. We evaluate proposals from 13 LLMs and compare six agents that train Gemma 4 12B under a budget of 384 GPU-hours per run. We measure training gains on BIRD-dev by comparing each tuned model with its base under the same inference procedure. Three findings emerge. First, proposal quality alone is an unreliable guide to training outcomes. Under fixed plans, the two highest-rated proposals both yield models that underperform their baselines. Second, training gains are more consistent when agents can revise their experiments in response to measured costs and validation results. All four agents tested under adaptive planning improve greedy execution accuracy over their matched baselines. Third, feedback across research iterations can improve both training and inference. Across three iterations, one agent uses prior BIRD-dev results and error analyses to raise final accuracy from 65.25% to 69.10%.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.41495
