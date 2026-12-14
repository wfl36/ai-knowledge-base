# MetaEnv: Scaling World Complexity in Tool Environment Synthesis

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-14  
**来源：** rss  

## 项目描述
arXiv:2612.17495v1 Announce Type: new Abstract: Training tool-use agents built on large language models (LLMs) requires executable environments. Recent work scales the number of synthesized environments and tools but overlooks world complexity, the amount of state and rules in each environment. As a result, these environments are far simpler than the real services they imitate. To close this gap, we propose scaling world complexity, which raises two challenges. First, source documentation such as API references describes a service's interface rather than its world. Second, complex worlds call for a synthesis pipeline tailored to each service. To address them, we present MetaEnv, in which a meta-agent (1) infers the state and rules the source documentation leaves implicit and (2) designs and orchestrates a pipeline of LLM subagents tailored to each service. With MetaEnv, we build 779 environments that keep as much state as the largest prior environments and enforce 3.6 times more rules and 8.2 times more rules that depend on other types of records than prior work on average. Across three LLM backbones, agents trained with MetaEnv outperform those trained on the strongest prior synthesis method by at least 11.4 points on average across four stateful tool-use benchmarks. Analyses show that both components of MetaEnv raise world complexity and that higher complexity yields stronger agents, identifying it as an overlooked axis for scaling environment synthesis.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.17495
