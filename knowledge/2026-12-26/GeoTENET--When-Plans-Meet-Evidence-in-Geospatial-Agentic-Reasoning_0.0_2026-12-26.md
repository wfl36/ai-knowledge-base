# GeoTENET: When Plans Meet Evidence in Geospatial Agentic Reasoning

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-26  
**来源：** rss  

## 项目描述
arXiv:2612.39907v1 Announce Type: new Abstract: Geospatial agents can execute valid tool calls yet answer the wrong question. Correcting these failures requires distinguishing errors in the intended workflow from errors in its execution. We introduce GeoTENET, a plan-execute-review framework that makes this distinction explicit. A planner specifies operations and their dependencies, while an executor grounds tool arguments in observations as they become available. A frozen reviewer compares the plan, selected tool results, and final answer against the question and visual evidence, directing re-execution for action-level errors or replanning for workflow-level failures. We train both roles on 14,538 paired examples reconstructed from OpenEarthAgent trajectories, using step references to keep plans independent of execution-derived values. We also upgrade OpenEarthAgent's perception tools to strengthen visual evidence. Controlled ablations show that review improves answer accuracy by 7.10 points with updated tools, while upgrading the tools adds 10.85 points with all three roles fixed.GeoTENET achieves the highest answer accuracy among compared agents on OpenEarthAgent, DORA, and Earth-Bench, transferring the same planner and executor adapters to both external benchmarks without further training.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.39907
