# Yachachiq-Yachakuq: Teacher-Student Transfer and Candidate Reranking for Puno Quechua ASR

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-17  
**来源：** rss  

## 项目描述
arXiv:2612.25566v1 Announce Type: new Abstract: We describe the Chana (PUCP) submissions to the Puno Quechua ASR shared task at SIMBig 2026. A LoRA-adapted 7B LLM-ASR teacher (yachachiq), trained on gold transcripts, labels extra audio and distils token-level knowledge into a 300M-encoder LLM-ASR student (yachakuq). We submit three systems defined by inference memory and speed, from a Chana-S that fits an 8 GB consumer GPU to a Chana-L that needs one 24 GB GPU, and in every class we pool candidate transcripts from several models and pick one with a pairwise reranker that uses word, character and subword Quechua language models with Puno dialect markers. Because training prompts are read by many speakers, we select all systems on held-out sentences and speakers rather than on seen prompts. On held-out data, distillation improves the student by 2.3 WER points on unseen scripted speech over same-data cross-entropy models, and reranking gains a further 0.9-1.6 points over majority voting in every class. On the official test, Chana-L, Chana-M and Chana-S reach 11.93, 12.11 and 13.73 WER, ranking first, second and fourth, against 18.81 for the strongest organiser baseline. Each class still leaves 4-5 WER points of oracle headroom, making candidate selection the most promising direction for future work.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.25566
