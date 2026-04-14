# 开集单细胞类型注释论文索引（主清单）

说明：
- 本清单聚焦 **2021–2026 年**、直接面向 **single-cell / scRNA-seq 细胞类型注释**，并显式处理 **unknown / unseen / novel cell types** 的方法论文。
- `状态` 含义：`已下载` = PDF 已保存到本目录；`未下载` = 公开入口已记录，但自动下载失败。
- 边界强相关论文见 `PAPER_BOUNDARY_INDEX.md`。

| 年份 | 论文 | Venue | 归类依据 | 状态 | 本地文件 / 入口 |
|---|---|---|---|---|---|
| 2021 | Leveraging the Cell Ontology to classify unseen cell types | Nature Communications | ontology-guided unseen cell type classification（OnClass） | 已下载 | `2021_Kimmel_OnClass_unseen_cell_types_NatCommun.pdf` |
| 2021 | Hierarchical progressive learning of cell identities in single-cell data | Nature Communications | hierarchical progressive learning + rejection/extension，显式处理未见类型 | 未下载 | https://www.nature.com/articles/s41467-021-23196-8 |
| 2022 | A machine learning-based method for automatically identifying novel cells in annotating single-cell RNA-seq data | Bioinformatics | 直接在注释流程中识别 novel cells | 未下载 | https://academic.oup.com/bioinformatics/article/38/21/4885/6694844 |
| 2022 | scEMAIL: Universal and Source-free Annotation Method for scRNA-seq Data with Novel Cell-type Perception | Genomics, Proteomics & Bioinformatics | source-free annotation + novel cell-type perception | 已下载 | `2022_scEMAIL_GPB.pdf` |
| 2023 | Cell-type annotation with accurate unseen cell-type identification using multiple references | PLOS Computational Biology | 多参考集 + unseen cell-type identification（mtANN） | 已下载 | `2023_mtANN_PLOSComputBiol.pdf` |
| 2023 | scGAD: a new task and end-to-end framework for generalized cell type annotation and discovery | Briefings in Bioinformatics | generalized annotation + discovery 统一建模 | 未下载 | https://academic.oup.com/bib/article/24/2/bbad045/7068949 |
| 2023 | Realistic Cell Type Annotation and Discovery for Single-cell RNA-seq Data | IJCAI 2023 | seen annotation + novel discovery（scPOT） | 已下载 | `2023_scPOT_IJCAI.pdf` |
| 2023 | SigPrimedNet: A Signaling-Informed Neural Network for scRNA-seq Annotation of Known and Unknown Cell Types | Biology | 明确 known/unknown cell type annotation | 未下载 | https://pmc.ncbi.nlm.nih.gov/articles/PMC10135788/ |
| 2024 | scDOT: enhancing single-cell RNA-Seq data annotation and uncovering novel cell types through multi-reference integration | Briefings in Bioinformatics | multi-reference + unseen/novel cell type identification | 未下载 | https://academic.oup.com/bib/article/25/2/bbae072/7618083 |
| 2024 | AnnoGCD: a generalized category discovery framework for automatic cell type annotation | NAR Genomics and Bioinformatics | generalized category discovery for known + novel cell types | 未下载 | https://academic.oup.com/nargab/article/6/4/lqae166/7916346 |
| 2024 | Distribution-Independent Cell Type Identification for Single-Cell RNA-seq Data | IJCAI 2024 | open-world / long-tailed identification（scDET） | 已下载 | `2024_scDET_IJCAI.pdf` |
| 2024 | scBOL: a universal cell type identification framework for single-cell and spatial transcriptomics data | Briefings in Bioinformatics | known annotation + novel target-only cell type clustering/discovery | 未下载 | https://academic.oup.com/bib/article/25/3/bbae188/7659284 |
| 2024 | eDOC: Explainable Decoding Out-of-domain Cell Types with Evidential Learning | arXiv | OOD / out-of-domain cell type decoding，直接面向未知细胞识别 | 已下载 | `2024_eDOC_arXiv.pdf` |
| 2025 | scAgent: Universal Single-Cell Annotation via a LLM Agent | arXiv | universal annotation + novel cell type discovery | 已下载 | `2025_scAgent_arXiv.pdf` |
| 2025 | HiCat: a semi-supervised approach for cell type annotation | Briefings in Bioinformatics | semi-supervised annotation，显式覆盖 known / novel cell type 设定 | 未下载 | https://academic.oup.com/bib/article/26/4/bbaf428/8238522 |
| 2025 | scHeteroNet: A Heterophily-Aware Graph Neural Network for Accurate Cell Type Annotation and Novel Cell Detection | Advanced Science | 直接做 annotation + novel cell detection | 未下载 | https://pmc.ncbi.nlm.nih.gov/articles/PMC12021051/ |
| 2025 | Conformal inference for reliable single cell RNA-seq annotation | Bioinformatics | reliable annotation + unseen / OOD cell type detection | 未下载 | https://academic.oup.com/bioinformatics/article/41/10/btaf521/8257682 |
| 2025 | UniCell: Towards a Unified Solution for Cell Annotation, Nomenclature Harmonization, Atlas Construction in Single-Cell Transcriptomics | bioRxiv | confidence-guided novelty detection，覆盖 previously unseen cell types | 未下载 | https://sciety.org/articles/activity/10.1101/2025.05.06.652331 |
| 2025 | SpikGPT: A High-Accuracy and Interpretable Spiking Attention Framework for Single-Cell Annotation | arXiv | 显式设置 Unknown 类，处理 previously unseen cell populations | 已下载 | `2025_SpikGPT_arXiv.pdf` |
| 2026 | CellMaster: Collaborative Cell Type Annotation in Single-Cell Analysis | arXiv | annotation + rare/novel cell state handling | 已下载 | `2026_CellMaster_arXiv.pdf` |

## 当前已下载 PDF（11 篇）

- `2021_Kimmel_OnClass_unseen_cell_types_NatCommun.pdf`
- `2022_scEMAIL_GPB.pdf`
- `2022_scAnnotatR_BMCBioinformatics.pdf`
- `2022_ScType_NatCommun.pdf`
- `2023_mtANN_PLOSComputBiol.pdf`
- `2023_scPOT_IJCAI.pdf`
- `2024_scDET_IJCAI.pdf`
- `2024_eDOC_arXiv.pdf`
- `2025_scAgent_arXiv.pdf`
- `2025_SpikGPT_arXiv.pdf`
- `2026_CellMaster_arXiv.pdf`

其中 `scAnnotatR` 和 `ScType` 属于边界强相关论文，因此也列入了本地下载集合，但其学术定位见 `PAPER_BOUNDARY_INDEX.md`。
