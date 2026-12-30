# Towards Optimal Quality-Speed Trade-off: The Spectral Geometry of Parallel Decoding in Masked Diffusion Language Models

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-30  
**来源：** rss  

## 项目描述
arXiv:2612.41789v1 Announce Type: new Abstract: Masked diffusion language models unmask multiple tokens per forward pass, yet parallel decoding breaks reasoning and code whenever coupled tokens commit simultaneously. Using the Efron-Stein interaction decomposition, we prove that parallel distortion equals to second order the energy of token groups whose latest-revealed members tie in the same round, and that merging rounds in time creates those exact spatial ties. On a switching-edge family with state-dependent conditioning, every static schedule suffers a linear round gap against adaptive last-touch reservation, while unguarded early self-fills cross a sharp Brier reliability threshold even as raw predictive KL stays strictly positive. Counterfactual probing on Dream-7B and LLaDA-8B uncovers a matching raw-KL versus Brier inversion across split policies, showing why dependency signals must pair with reliability gating. Guided by these principles, we introduce LastTouch, a training-free decoder combining reliability-gated value-sensitive influence with last-touch reservation that advances the quality-latency frontier across mathematical reasoning and code generation.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.41789
