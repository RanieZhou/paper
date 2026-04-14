# 开集单细胞类型注释论文索引（边界强相关）

说明：
- 这些论文与“未知/未见/新型细胞识别”高度相关，但不一定都属于最严格意义上的 open-set scRNA-seq annotation 主线。
- 按你的要求，这些论文也被纳入收集范围。

| 年份 | 论文 | Venue | 边界原因 | 状态 | 入口 |
|---|---|---|---|---|---|
| 2022 | scAnnotatR: framework to accurately classify cell types in single-cell RNA-sequencing data | BMC Bioinformatics | 核心是“避免把 unknown 强行错分”，但不是完整 open-set 方法框架 | 已下载 | `2022_scAnnotatR_BMCBioinformatics.pdf` |
| 2022 | Fully-automated and ultra-fast cell-type identification using specific marker combinations from single-cell transcriptomic data | Nature Communications | ScType 会给低置信度/未知簇打 unknown，更偏 marker-based annotation 工具 | 已下载 | `2022_ScType_NatCommun.pdf` |
| 2024 | scPLAN: a hierarchical computational framework for single transcriptomics data annotation, integration and cell-type label refinement | Briefings in Bioinformatics | 强调 hierarchy / label refinement，并提到 potential novel cell types，但 unknown 识别不是唯一主轴 | 未下载 | https://academic.oup.com/bib/article/doi/10.1093/bib/bbae305/7699990 |
| 2024 | Detecting novel cell type in single-cell chromatin accessibility data via open-set domain adaptation | Briefings in Bioinformatics | 任务非常贴近，但主模态是 scATAC-seq，不是纯 scRNA-seq | 未下载 | https://academic.oup.com/bib/article/25/5/bbae370/7723313 |
| 2025 | CellTypeAgent: Trustworthy cell type annotation with Large Language Models | PMC full text / arXiv | 主要是 trustworthy annotation；与未知细胞识别相关，但摘要中 open-set 表述不如主清单明确 | 未下载 | https://arxiv.org/abs/2505.08844 |
| 2025 | SRNC: semi-supervised learning for robust novel cell-type identification in single cell RNA sequencing data | PMC full text | 主题很贴近，但当前检索到的正式发表信息不够完整，先作为边界补充项保留 | 未下载 | https://pmc.ncbi.nlm.nih.gov/articles/PMC12934016/ |

## 与主题相关但未纳入主/边界清单的类型

以下类型这次不作为主收集目标：
- 纯综述 / benchmark
- 只做 closed-set annotation 的工具
- 只做 rare cell discovery / clustering，而没有 annotation 主任务
- spatial / scATAC / foundation model 论文中仅顺带提到 unknown/novel cells 的工作
