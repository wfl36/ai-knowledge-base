# When and Why Gating Helps Attention

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-30  
**来源：** rss  

## 项目描述
arXiv:2612.41667v1 Announce Type: new Abstract: In this version of the work, we compare a G1 position output gate against a learned sink logit in decoder-only Transformers. Both mechanisms lower held-out loss, but G1, with 8,224 extra parameters, does not bring any meaningful gain over the sink with only just 32 at this scale of 4.3M parameters. However, behind this small difference, our explorations revealed useful behaviours of G1. Much of what its gates depend on is the identity of the current token, and the gates are not sparse. Interestingly, the cost of removing the gates (replacing them with their mean values) is largest for multi-token words and names, which are the instances the model often has to copy from context, and it is larger again for repeated words.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.41667
