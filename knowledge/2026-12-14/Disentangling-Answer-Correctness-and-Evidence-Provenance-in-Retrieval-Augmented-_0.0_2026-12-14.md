# Disentangling Answer Correctness and Evidence Provenance in Retrieval-Augmented Generation for Engineering Standards

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-14  
**来源：** rss  

## 项目描述
arXiv:2612.17422v1 Announce Type: new Abstract: Retrieval-Augmented Generation (RAG) systems are commonly evaluated by retrieval performance and answer correctness, but a correct answer does not imply that a model can reliably produce citations that software can verify. In a 2x2 controlled experiment with Qwen3-14B, we compare a base model and a domain-supervised fine-tuned (SFT) model with and without RAG. With RAG enabled, their strict answer correctness rates are 83% and 80%, respectively, while their end-to-end traceability success rates under the frozen evaluation protocol are 90% and 4%. Further analysis shows that the dominant failure in the latter configuration is not a collapse in answer quality, but unstable compliance of the historical domain-SFT configuration with the structured citation protocol, leading to missing, invalid, or deterministically unresolvable citation IDs. Motivated by this observation, we separate reliability in high-constraint RAG systems into three layers: evidence availability, answer correctness, and provenance integrity. We further adopt a simple deterministic provenance design in which the language model returns only an answer and local citation IDs from the current evidence package, while formal source information is resolved by software from those IDs. We provide a layered evaluation method and an accompanying synthetic reference implementation for validating local citations, deterministic provenance resolution, and representative failure modes.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.17422
