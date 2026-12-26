# Look It Up: A Static Token Table Carries Most of a Routed FFN's Gain

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-26  
**来源：** rss  

## 项目描述
arXiv:2612.39962v1 Announce Type: new Abstract: A language model can use context to choose how many and which groups of feed-forward units process each token. How much of the benefit can a new model recover if it knows only which groups each token type usually uses? We extract a lookup table from a trained router, discard the model weights and train a new model with the table fixed. On OpenWebText, the table recovers 85% of the router's reduction in validation loss over a 124M-parameter GPT-2 at comparable compute. When we exchange rows among tokens of equal width and similar frequency, recovery falls to 60%. Each group runs almost as often as before, yet, at our default learning rate, loss rises in all eight paired comparisons at 51M and 124M. At 51M, tables also transfer across seeds and corpora. These default-rate results suggest that a router learns a reusable pattern of parameter sharing, which a new model can use without contextual routing. Whether its value lies in sharing within layers or alignment across layers remains open.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.39962
