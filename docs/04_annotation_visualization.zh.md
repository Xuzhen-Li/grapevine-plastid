# 4. 注释和作图工具

**GeSeq**（Tillich 等 2017，全文）题名为通用、准确的细胞器基因组注释工具，是网页端注释器。**CPGAVAS2**（Shi 等 2019，全文）是整合的质体序列注释与分析工具。

**PGA**（Qu、Moore、Li 和 Yi 2019，全文）为可一次注释多个质体的命令行工具。摘要写它把已注释的参考质体当作 query、把未注释的目标质体当作 subject 来定位基因，称为 reverse query-subject BLAST，并识别基因和内含子边界以及内含子丢失，输出 GenBank 和日志。项目仓库位于 https://github.com/quxiaojian/PGA。

**ODNA**（2023，全文）用机器学习识别细胞器 DNA，不是基因注释器。

**OGDRAW** 我们读了 2013 年全文（物理图谱工具包）和 2019 年 1.3.1 版全文。后者把 OGDRAW 称为绘制质体和线粒体基因组图的标准工具，并写明新前端、本地 NCBI RefSeq 细胞器库、一次处理多个（multi-）GenBank 文件，以及服务器 https://chlorobox.mpimp-golm.mpg.de/OGDraw.html。**Chloroplot**（Zheng 等 2020，全文）是在线绘制细胞器基因组图的程序。**IRscope**（2018，仅摘要）用于查看叶绿体 IR 连接区，我们没有全文。

![葛藟（Vitis flexuosa，A）与山葡萄（V. amurensis，B）完整叶绿体基因组的环形图谱，基因按功能着色。](../figures/verified_20261224/vitisplastome2024_fig2_chloroplast_maps.png)

*葛藟（Vitis flexuosa，A）与山葡萄（V. amurensis，B）完整叶绿体基因组的环形图谱，基因按功能着色。* Kim JH, Kim K, Kim Y 等（2024），*Genes* 15，Fig. 2。[doi:10.3390/genes15060761](https://doi.org/10.3390/genes15060761)。许可：CC BY 4.0；从渲染的文章页面裁出图本身，内容未改动。

![葡萄品种叶绿体基因组中 LSC、IRb、SSC 与 IRa 区域边界的比较。](../figures/verified_20261224/G07_M085_vitis_plastome_IR_boundary_comparison_PMC11432254_fig2.jpg)

*葡萄品种叶绿体基因组中 LSC、IRb、SSC 与 IRa 区域边界的比较。* Sharko F, Petrova K, Patrushev M 等（2024），*International Journal of Molecular Sciences* 25，Fig. 2。[doi:10.3390/ijms25189928](https://doi.org/10.3390/ijms25189928)（PMC11432254）。许可：CC BY 4.0；原样转载，未改动。

![葡萄属物种叶绿体基因组反向重复边界的比较。](../figures/verified_20261224/G08_M085_vitis_species_plastome_IR_boundaries_PMC11203327_fig6.jpg)

*葡萄属物种叶绿体基因组反向重复边界的比较。* Kim JH, Kim K, Kim Y 等（2024），*Genes* 15，Fig. 6。[doi:10.3390/genes15060761](https://doi.org/10.3390/genes15060761)（PMC11203327）。许可：CC BY 4.0；原样转载，未改动。

论断—出处表见 [04_annotation_visualization.md](04_annotation_visualization.md)。
