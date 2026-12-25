# (Why) Are AI Models Dishonest?

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-25  
**来源：** rss  

## 项目描述
arXiv:2612.37768v1 Announce Type: new Abstract: Large language models may generate "dishonest" claims that contradict their internal beliefs when pressured to do so. Prior work attributes model dishonesty to training that rewards agreeable responses, but leaves open which contextual features lead a model to lie. We treat a model's statement as the outcome of its internal belief, the information and pressure in its context, and the weight it assigns to each, and test this framework with Llama-3.1-8B-Instruct on the MASK benchmark. We measure the model's uncertainty, code each pressure prompt into 13 categories of span by communicative function, measure the attention the model's response gives each category, and manipulate the model's reliance on the prompt by biasing its attention during generation. We find that dishonesty is not explained by uncertainty. Prompts with more explicit threats are less likely to produce lies. Lying is associated with higher attention to the support proof of a false proposition, while honest responses attend more to true statements and to the explicit instructions. The more the model attends to the prompt, the more likely it is to lie, and reducing that attention modestly raises honesty. Testing three closed commercial models, we further find that rates of lying differ widely despite similar accuracy. These findings locate the source of model dishonesty in how a model weighs its context against its prior, and imply that preventing it requires accountability from those who shape the model's context, not only from those who train it. They also suggest that persuasion drives much of this behavior rather than coercion. If so, models may not be dishonest in the way humans are: rather than knowingly stating falsehoods, they update their beliefs based on given contexts.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.37768
