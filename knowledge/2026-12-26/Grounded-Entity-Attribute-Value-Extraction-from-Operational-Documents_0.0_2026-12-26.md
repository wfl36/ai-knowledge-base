# Grounded Entity-Attribute-Value Extraction from Operational Documents

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-26  
**来源：** rss  

## 项目描述
arXiv:2612.39997v1 Announce Type: new Abstract: Extracting reusable entity-attribute-value (EAV) records from operational documents requires locating the relevant text, associating the fields correctly, and avoiding extraction from passages that make no claim. We evaluate an encoder-based pipeline with a fine-tuned span highlighter, four grouping methods, and an optional classifier for rejecting nonclaim passages, on human-annotated technical documentation for a commercial cloud computing service. Across five paired seeds, the precision-constrained configuration with the highest validation F1 reaches $71.02 \pm 3.93$% precision, $58.68 \pm 1.83$% recall, and $64.19 \pm 1.46$ exact-EAV F1 on a test set containing claims and nonclaims. A policy-guided zero-shot LLM baseline reaches 57.14 exact-EAV F1 on the same test set. Rejecting passages classified as nonclaims increases mean test precision at the cost of recall. Diagnostic experiments that supply gold entity, attribute, and value spans improve mean F1 for three grouping methods but lower it for the fourth when model weights and decision rules remain fixed.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.39997
