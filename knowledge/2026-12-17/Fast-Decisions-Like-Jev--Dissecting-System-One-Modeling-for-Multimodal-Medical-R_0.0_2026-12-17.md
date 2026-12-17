# Fast Decisions Like Jev: Dissecting System One Modeling for Multimodal Medical Reasoning

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-17  
**来源：** rss  

## 项目描述
arXiv:2612.23041v1 Announce Type: new Abstract: Many medical decisions are naturally bounded: selecting among diagnostic alternatives, answering structured clinical questions, or choosing among predefined findings does not require generating arbitrary text. Yet modern vision-language models (VLMs) typically approach these problems through autoregressive (AR) generation, producing an answer token by token before mapping it back to a decision. The emerging System One paradigm like Typesafe's Jev offers a different approach: when the possible outcomes are known, models can make the decision directly. However, these design choices have not been systematically disentangled for multimodal medical decision making under shared backbones, tasks, and evaluation conditions. We present Medical SysOne, a controlled empirical study of this design space across seven medical QA and VQA benchmarks. Rather than treating generation and direct decision models as two endpoints, we progressively examine what is gained by removing autoregressive decoding, learning specifically for decision making, adapting the underlying model, and ultimately moving from autoregressive to non-autoregressive (NAR) decision models. We further investigate how model confidence can support selective answering and abstention at inference time. Our study reveals that moving from generation to direct medical decisions is not a single-step improvement: choices that benefit efficiency do not necessarily produce the best predictions, and choices that improve accuracy do not always yield more reliable confidence. The resulting trade-offs also change across text and vision tasks and between AR and NAR models. These findings challenge the assumption that there is a single best route to System One medical reasoning and instead expose a set of design choices governing when generation can be removed, when decision-specific learning helps, and when a model should answer at all.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.23041
