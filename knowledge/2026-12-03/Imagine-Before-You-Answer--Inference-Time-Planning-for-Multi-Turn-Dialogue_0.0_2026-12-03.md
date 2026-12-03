# Imagine Before You Answer: Inference-Time Planning for Multi-Turn Dialogue

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-03  
**来源：** rss  

## 项目描述
arXiv:2612.02814v1 Announce Type: new Abstract: RLHF-trained language models are typically optimized during training for the quality of individual responses and deployed with fixed parameters, without explicitly optimizing for how each response shapes subsequent user behavior. Yet dialogue is inherently sequential: a response that appears preferable in isolation, such as a confident answer to an ambiguous request, may lead to a worse conversational outcome than a seemingly less helpful response, such as a clarifying question. We propose imagined-conversation planning, an inference-time method that couples a preference oracle, an LLM-based user simulator, and a conversation-level value function. For each candidate response, the model imagines how the conversation would unfold over $H$ assistant-user exchanges, evaluates the resulting trajectories using turn-level preference rewards, a terminal conversation score, or their combination, and selects the candidate with the highest estimated objective, inspired by the principles of model predictive control. We use a preference reward defined relative to a fixed reference policy to avoid the degeneracy of comparing a policy against its own samples. We also discuss gradient-based local policy adaptation as an extension and examine the challenges of differentiating through discrete rollouts. We evaluate the resulting conversations on PRISM and ColBench, using multiple LLM-based evaluators to compare the three planning objectives against direct sampling and Best-of-$K$ selection. Our preliminary results highlight the potential of conversational lookahead to improve response selection and suggest that the effectiveness of inference-time planning depends on the choice of planning objective.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.02814
