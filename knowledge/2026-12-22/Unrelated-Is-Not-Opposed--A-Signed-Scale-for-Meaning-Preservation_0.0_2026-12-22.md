# Unrelated Is Not Opposed: A Signed Scale for Meaning Preservation

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-22  
**来源：** rss  

## 项目描述
arXiv:2612.31726v1 Announce Type: new Abstract: Meaning preservation metrics output a non-negative score and cannot represent opposition: MeaningBERT scores "The price of gas rose this week" and "The price of gas fell this week" at 76.42 out of 100. We propose a signed scale on that weights an existing similarity metric by the probability, given by a polarity head, that one sentence contradicts the other, so unrelated sentences score 0 and contradictions score below that. A polarity head trained on inference data with generated identical, unrelated, and antonym pairs catches negations and most unseen antonyms, which a negation word list cannot. At a threshold of 50, contradictions make up 14.10% of the pairs an unsigned metric accepts, against 1.26% to 2.03% with the signed score. When each method keeps the same share of entailments (98.43%), the SICK test contradictions accepted, out of 712, fall from 313 to 33.20 on average with our recommended head and to 20 with an off-the-shelf inference model, and the reduction comes from the contradiction probability, not from the sign.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.31726
