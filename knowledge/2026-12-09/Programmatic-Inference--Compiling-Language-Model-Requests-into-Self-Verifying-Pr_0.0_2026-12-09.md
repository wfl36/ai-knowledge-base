# Programmatic Inference: Compiling Language-Model Requests into Self-Verifying Programs

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-09  
**来源：** rss  

## 项目描述
arXiv:2612.08326v1 Announce Type: new Abstract: Conventional language-model inference treats each request as a single answer-generation task, making it difficult to verify individual requirements, localize failures, or repair only the part that failed. We introduce \emph{Programmatic Inference} (ProgInf), an inference paradigm in which a model compiles a bounded natural-language request into an executable, request-specific program. The model synthesizes the complete program, including any decomposition, dependencies, control flow, instruction-derived verifiers, and local repair policy. Each program is scoped to one request, performs deterministic operations in Python, and delegates semantic operations to language-model calls. We train program generators from Granite-4.1-3B and Granite-4.1-8B through supervised fine-tuning followed by GRPO, rewarding answer quality and program construction. The corresponding frozen base model answers the program's model calls. Across seven instruction-following benchmarks and three capability probes, Programmatic Inference improves over direct generation by 4.7 and 5.3 points on the instruction-following macro, and by 4.4 and 5.0 points overall, for 3B and 8B respectively. On fixed programs, local repair adds gains with fewer generated tokens than rejection sampling or Best-of-$N$. Executing the same 3B-generated programs with an 8B executor provides further gains without retraining the generator. Demo: https://huggingface.co/spaces/ibm-granite/prompt2program

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.08326
