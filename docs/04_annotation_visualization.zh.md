# 4. 注释和作图工具

## 注释工具

**GeSeq**（Tillich 等 2017，全文，doi:10.1093/nar/gkx391）是细胞器基因组的网页端注释工具，题名将其概括为通用、准确的细胞器基因组注释。判断其适用范围与准确性，应直接依据原文摘要和结果部分，不依赖缺乏文档说明的参数选项。针对质体基因组，**CPGAVAS2**（Shi 等 2019，全文，doi:10.1093/nar/gkz345）在题名中表述为整合的质体序列注释与分析工具。

命令行批量注释可用 **PGA（Plastid Genome Annotator）**（Qu、Moore、Li 和 Yi 2019，全文，doi:10.1186/s13007-019-0435-7），可在单次运行中处理多个质体基因组。原文摘要说明了其检索策略与输出文件：

> “与现有工具不同，PGA 以参考质体基因组为 query、以未注释的目标质体基因组为 subject 来定位基因，作者将这一方法称为反向 query-subject BLAST 检索（reverse query-subject BLAST search approach）。PGA 可准确识别基因与内含子边界以及内含子丢失，并输出 GenBank 格式文件和用于辅助核验注释结果的日志文件。”

论文与已查阅的仓库 README 均给出项目主页：https://github.com/quxiaojian/PGA。

**ODNA**（2023，全文，doi:10.1093/bioinformatics/btad326）的题名为“ODNA: identification of organellar DNA by machine learning”。它的定位与上述工具不同，是用机器学习识别细胞器 DNA 的分类器，并非基因注释工具。

## 作图与 IR 边界

**OGDRAW** 共查阅两个版本的全文。Lohse、Drechsel、Kahlau 和 Bock（2013，全文，doi:10.1093/nar/gkt289）将 OrganellarGenomeDRAW 介绍为用于生成质体和线粒体基因组物理图谱的工具套件。此后，Greiner、Lehwark 和 Bock（2019，全文，doi:10.1093/nar/gkz238）发布 1.3.1 版，将其称为“绘制质体和线粒体基因组图示的标准工具”。该版本配备全新前端与本地 NCBI RefSeq 细胞器数据库副本，并支持单次运行处理多个（multi-）GenBank 文件。摘要同时给出访问地址：“新版 OGDRAW 服务器可通过 https://chlorobox.mpimp-golm.mpg.de/OGDraw.html 访问。”

**Chloroplot**（Zheng 等 2020，全文，doi:10.3389/fgene.2020.576124）同样提供在线绘图，题名为细胞器基因组多功能在线绘图程序。针对叶绿体连接位点，**IRscope**（Amiryousefi、Hyvönen 和 Poczai 2018，仅摘要，doi:10.1093/bioinformatics/bty220）是用于可视化叶绿体基因组连接位点的在线程序。由于未获取全文，此处对 IRscope 的说明仅依据摘要。

![葛藟（Vitis flexuosa，A）与山葡萄（V. amurensis，B）完整叶绿体基因组的环形图谱，基因按功能着色。](../figures/verified_20261224/vitisplastome2024_fig2_chloroplast_maps.png)

*葛藟（Vitis flexuosa，A）与山葡萄（V. amurensis，B）完整叶绿体基因组的环形图谱，基因按功能着色。* Kim JH, Kim K, Kim Y 等（2024），*Genes* 15，Fig. 2。[doi:10.3390/genes15060761](https://doi.org/10.3390/genes15060761)。许可：CC BY 4.0；从渲染的文章页面裁出图本身，内容未改动。

![葡萄品种叶绿体基因组中 LSC、IRb、SSC 与 IRa 区域边界的比较。](../figures/verified_20261224/G07_M085_vitis_plastome_IR_boundary_comparison_PMC11432254_fig2.jpg)

*葡萄品种叶绿体基因组中 LSC、IRb、SSC 与 IRa 区域边界的比较。* Sharko F, Petrova K, Patrushev M 等（2024），*International Journal of Molecular Sciences* 25，Fig. 2。[doi:10.3390/ijms25189928](https://doi.org/10.3390/ijms25189928)（PMC11432254）。许可：CC BY 4.0；原样转载，未改动。

![葡萄属物种叶绿体基因组反向重复边界的比较。](../figures/verified_20261224/G08_M085_vitis_species_plastome_IR_boundaries_PMC11203327_fig6.jpg)

*葡萄属物种叶绿体基因组反向重复边界的比较。* Kim JH, Kim K, Kim Y 等（2024），*Genes* 15，Fig. 6。[doi:10.3390/genes15060761](https://doi.org/10.3390/genes15060761)（PMC11203327）。许可：CC BY 4.0；原样转载，未改动。

## 论断与出处对照表

| 论断 | 出处 | 引用语句或图表 | 查阅范围 |
|---|---|---|---|
| GeSeq 注释细胞器基因组 | doi:10.1093/nar/gkx391 | 论文题名 | 全文（PMC5570176） |
| CPGAVAS2 是整合的质体注释与分析工具 | doi:10.1093/nar/gkz345 | 论文题名 | 全文（PMC6602467） |
| PGA：反向 query-subject BLAST；单次运行注释多个质体；输出 GenBank 与日志；GitHub 仓库 quxiaojian/PGA | doi:10.1186/s13007-019-0435-7 ; https://github.com/quxiaojian/PGA | 上文引用的摘要句子 | 全文（PMC6528300）+ README |
| ODNA 通过机器学习识别细胞器 DNA | doi:10.1093/bioinformatics/btad326 | 论文题名 | 全文（PMC10229373） |
| OGDRAW 2013：生成质体与线粒体基因组物理图谱 | doi:10.1093/nar/gkt289 | 论文题名 | 全文（PMC3692101） |
| OGDRAW 1.3.1 定位为标准作图工具；本地 RefSeq 副本；多（multi-）GenBank 输入；提供服务器地址 | doi:10.1093/nar/gkz238 | 上文引用的摘要句子 | 全文（PMC6602502） |
| Chloroplot：细胞器基因组在线绘图 | doi:10.3389/fgene.2020.576124 | 论文题名 | 全文（PMC7545089） |
| IRscope 可视化叶绿体 IR 连接位点 | doi:10.1093/bioinformatics/bty220 | 论文题名 | 仅摘要 |

英文版对照表见 [04_annotation_visualization.md](04_annotation_visualization.md)。
