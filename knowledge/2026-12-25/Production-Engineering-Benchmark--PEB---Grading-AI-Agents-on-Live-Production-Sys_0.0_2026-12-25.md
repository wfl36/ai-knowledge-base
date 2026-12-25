# Production Engineering Benchmark (PEB): Grading AI Agents on Live Production Systems

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-25  
**来源：** rss  

## 项目描述
arXiv:2612.37838v1 Announce Type: new Abstract: AI agents are increasingly used for complex, real-world engineering work. Yet current frontier benchmarks still grade them with fixed tests in frozen environments, leaving many production-grade situations unevaluated. In production engineering, an agent changes a system that is already running and serving users, ships the change through the team's release process, and makes sure it still works as production moves on. Existing live-system benchmarks focus mostly on incident response, where the agent changes production directly rather than through a release process. We introduce the Production Engineering Benchmark (PEB), 41 tasks drawn from everyday work in data engineering, infrastructure, ML, SRE, and product. Each task gives an agent a running system that keeps operating while the agent works, and an incomplete ticket. The fact that decides whether the obvious change is safe is left out, and the agent must find it in places such as live state, logs, or another team's closed issue. Every change must ship through git and the team's deploy process, and holding back earns credit when shipping is unsafe. The verifier then replays production forward through restarts, scheduled runs, and late data, and grades the resulting state rather than trusting the agent's report. A separate harm score records damage such as outages and data loss, and every grader is tested against control solutions before release. Across 40 models, Gemini 4 Neon fully solves 31% of its runs, followed by GPT-6.3 Astra (22%) and Fable 5.2 (16%). Of the runs agents resolved as done, 76% scored below 0.5 once production moved on. Only Gemini 4 Neon reported done with correct work and no serious harm on more than half of its runs. We release 10 tasks publicly and hold out the rest.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.37838
