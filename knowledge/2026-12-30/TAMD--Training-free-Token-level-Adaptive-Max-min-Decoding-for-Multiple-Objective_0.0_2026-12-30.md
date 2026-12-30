# TAMD: Training-free Token-level Adaptive Max-min Decoding for Multiple Objectives

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-30  
**来源：** rss  

## 项目描述
arXiv:2612.41622v1 Announce Type: new Abstract: Aligning language models to multiple human preferences is essential for serving diverse user needs, as real-world applications often require balancing objectives such as helpfulness, safety, sentiment, and task performance. We study training-free max-min alignment, where existing expert models, each optimized for a different preference dimension, are leveraged at decoding time to generate responses that balance these objectives, especially the worst-performing one. Unlike classical multi-objective RLHF methods which require training reward models and optimizing the final policy, our training-free setting assumes only access to existing expert models, without further training or explicit reward models. Recent training-free approaches combine existing experts through model merging or logits-level multi-objective decoding, but typically use fixed aggregation weights across all prompts and token positions, limiting their ability to handle context-dependent objective conflicts. We propose a decoding-time algorithm that adaptively combines expert logits at the token level using implicit reward signals derived from the models themselves. By shifting weights toward the current bottleneck objective during generation, our method avoids relying on a fixed global trade-off. Experiments on diverse multi-objective alignment tasks show that our method achieves stronger max-min performance than existing baselines without requiring additional training.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.41622
