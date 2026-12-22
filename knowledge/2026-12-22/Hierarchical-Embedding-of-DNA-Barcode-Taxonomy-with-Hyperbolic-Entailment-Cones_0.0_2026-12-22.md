# Hierarchical Embedding of DNA Barcode Taxonomy with Hyperbolic Entailment Cones

**评分：** 0.0  
**状态：** 待复核  
**标签：** 无  
**更新日期：** 2026-12-22  
**来源：** rss  

## 项目描述
arXiv:2612.31618v1 Announce Type: new Abstract: DNA barcodes are widely used to assign specimens to taxa, but existing barcode encoders learn embeddings that do not reflect the taxonomic hierarchy. We embed taxonomic labels and DNA barcodes in a shared hyperbolic space in which each taxon's entailment cone lies inside its parent's cone and does not overlap its siblings' cones. Unlike methods that classify barcodes by matching them against a labelled reference library of exemplar samples, our method can be deployed on barcodes of species not seen during training. Samples are detected as unseen if they lie outside all learnt species cones (84.62% recall), whilst also classifying them at genus level (73.09% accuracy) and higher ranks via nearest-label retrieval. Compared with stacked entailment loss (SEL), our method keeps almost all species cones fully inside their genus cones (99.98% vs. 22.29% for SEL) and SEL detects no unseen species. Relative to an entailment and contrastive baseline adapted from MERU, which does not maintain hierarchical structure between label embeddings from different ranks, our method preserves the hierarchy while flagging far fewer seen-species samples as unseen (8.80% vs. 27.34%) at a similar recall.

## 综合总结
LLM 调用失败或响应解析失败

## 技术栈
- 未标注

## 分析摘要
### 技术先进性 (评分: 0.0/10)


### 实用性 (评分: 0.0/10)


### 社区活跃度 (评分: 0.0/10)


## 项目链接
https://arxiv.org/abs/2612.31618
