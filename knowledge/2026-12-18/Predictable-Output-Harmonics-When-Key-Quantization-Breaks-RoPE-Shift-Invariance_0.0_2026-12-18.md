# Predictable Output Harmonics When Key Quantization Breaks RoPE Shift Invariance

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-18  
**来源：** rss  

## 项目描述
arXiv:2612.27635v1 Announce Type: new Abstract: Rotary position embeddings (RoPE) make attention invariant to global position shifts in exact arithmetic. We show that key quantization can break this invariance in a mathematically predictable manner, producing structured harmonics in language model logits. We derive spectral selection rules governed by quantizer symmetry rather than bit width, enabling predictions of harmonic migration, phase evolution, and selective cancellation. We investigate these predictions across eight language models spanning four model families, 0.6B to 7B parameters, and four input domains. In exploratory six-model experiments, transcribed from stage summaries whose raw curves are still being audited, the first two harmonics follow both predicted migration directions under all 48 experimental conditions, with 97.9% (282/288) agreement across the first six harmonic orders. Controlled interventions demonstrate harmonic controllability and nonlinear generation of higher-order harmonics from fundamental perturbations. We further prove that changing the quantization coordinate frame restores position-shift invariance in exact arithmetic at unchanged cache storage cost, while distinguishing positional stability from prediction fidelity. Our findings establish a mathematical link between quantizer geometry and model output spectra, providing a framework for predicting, controlling, and diagnosing quantization-induced positional errors.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.27635
