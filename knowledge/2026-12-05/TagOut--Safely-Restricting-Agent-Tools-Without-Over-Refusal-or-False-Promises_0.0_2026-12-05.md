# TagOut: Safely Restricting Agent Tools Without Over-Refusal or False Promises

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-05  
**来源：** rss  

## 项目描述
arXiv:2612.04470v1 Announce Type: new Abstract: AI agents often run in restricted sessions where some tools must stay off, like a temporary chat without memory or a read-only mode. Banning an attached tool in the prompt often causes models to refuse harmless requests or call it anyway. Silently hiding the tool leaves the model unaware of the limit, so it may confidently promise actions it cannot perform. We introduce TagOut, a training-free defense that enforces a single allowed-tool list at runtime while updating what the model sees. It drops restricted tool definitions and adds a brief redirect notice explaining what is unavailable and how to help instead. Across three agent domains, TagOut executes zero restricted calls and eliminates false promises. Compared with prompt bans, it turns dead ends into helpful responses and lowers OR-Bench-Hard false refusals even below an unrestricted agent.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.04470
