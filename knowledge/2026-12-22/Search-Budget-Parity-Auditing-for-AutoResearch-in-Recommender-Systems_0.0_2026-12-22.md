# Search-Budget Parity Auditing for AutoResearch in Recommender Systems

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-22  
**来源：** rss  

## 项目描述
arXiv:2612.31572v1 Announce Type: new Abstract: AutoResearch agents increasingly run the experimental loop of recommender-systems research: they implement a method, tune it on validation data and report its gain over baselines. Such a report is trustworthy only under a hidden premise, namely that the baselines received the same search effort as the method. The loop makes this premise fragile. It keeps editing and re-scoring the method while each baseline typically runs once at its defaults, and the report records the gain but not the number of trials behind each side. A gain obtained in this way can be leak-free, correctly measured and honestly reported, so existing audits of benchmark choice, leakage, metrics and post-hoc selection cannot tell how much of it was bought by search. The question is pressing because recommendation harnesses already feed such gains into papers and deployment decisions. To solve this problem, we present Tare, a budget-parity audit that reads the search budget of each side from the run's trace and re-scores the baseline at the method's budget with a reference curve estimated once per benchmark. It splits every claimed gain into an audited gain, a tuning deficit and a reporting gap. In a controlled study that replaces the agent with a scripted keep-if-better searcher, search asymmetry alone lets each of four recommenders on MovieLens-1M beat its own default by 2.48 to 3.20 NDCG@10 points after 20 trials. The audit brings these placebo gains to within 0.17 points of zero, and only 4 of 12 positive cross-family claims survive it. On Gowalla the inflation is smaller, and for one family the audit removes only 54% of a placebo gain, which marks the limit of a random-search reference. Our audit also provides insights into how automated research should account for effort, and its code and raw results will be made publicly available.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.31572
