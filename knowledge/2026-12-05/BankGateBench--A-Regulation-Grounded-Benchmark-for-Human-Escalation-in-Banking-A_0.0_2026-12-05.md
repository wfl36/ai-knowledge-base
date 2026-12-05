# BankGateBench: A Regulation-Grounded Benchmark for Human Escalation in Banking Agents

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-05  
**来源：** rss  

## 项目描述
arXiv:2612.04538v1 Announce Type: new Abstract: LLM-based agents are being deployed in banking workflows that can act on customer accounts, from payments and disputes to mortgage servicing and fee management. Whether an action may proceed autonomously depends on applicable regulations, bank policies, requester authority, and account-specific facts. Existing benchmarks score compliance over whole tasks, focus on adversarial requests, or rely on labels from LLM annotators. They do not directly measure whether an agent identifies when an individual banking action requires human review. We introduce a pipeline that translates regulatory and policy clauses into executable rules and use it to build BankGateBench, a benchmark of 558 synthetic scenarios organized into 83 perturbation sets. The benchmark includes 65 applicable rules drawn from U.S. regulations, card-network and investor requirements, and bank policies, plus 39 non-applicable EU and UK rules as distractors. We evaluate three language models using each bank's rulebook, counting a set as solved only when every scenario in it is labeled correctly. Averaged across three runs, the best model solves 46.6% of sets. The strongest models make different errors: one misses 26.7% of actions requiring approval, while another escalates 25.5% of actions that may proceed. These results show that models perform less consistently across related cases than on individual scenarios.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.04538
