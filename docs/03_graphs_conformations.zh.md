# 3. 组装图和多种构型

用组装图报告植物线粒体 DNA，往往比单环更准确。本章仅收录实际打开查阅过的原始论文与工具 README 中的表述。

## 为什么要用组装图

Kozik 等（2019，全文）将论文命名为“The alternative reality of plant mitochondrial DNA: One ring does not rule them all”。该文明确反对以单一主环默认概括植物 mtDNA。

![重复序列之间的重组使植物线粒体基因组的主异构体产生次要异构体。](../figures/verified_20261224/S11_mito2019_fig5_isoform_recombination_schematic.png)

*重复序列之间的重组使植物线粒体基因组的主异构体产生次要异构体。* Kozik A 等（2019），*PLOS Genetics* 15，Fig. 5（示意图部分）。[doi:10.1371/journal.pgen.1008373](https://doi.org/10.1371/journal.pgen.1008373)（PMC6742443）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

这一结构特征有明确的生物学基础。Gualberto 和 Newton（2017，仅摘要）早已指出，重复序列处的重组会产生亚基因组形式，即便在同一物种内也能引起广泛的基因组变异（原文：“generate[s] subgenomic forms and extensive genomic variation even within the same species”）。Fischer 等（2022，全文，doi:10.1093/nargab/lqac027）在“Graph-based models of the *Oenothera* mitochondrial genome capture the enormous complexity of higher plant mitochondrial DNA organization”中，以月见草（*Oenothera*）线粒体基因组提供了用图模型刻画这种复杂性的具体实例。

He 等（2023，仅摘要；第一作者为 He W，而非 Wang；doi:10.1093/bib/bbac522）在“Master graph: an essential integrated assembly model for the plant mitogenome based on a graph-based framework”中提出了一套基于图的序列组装工具包（graph-based sequence assembly toolkit，GSAT），用于构建线粒体主图（mitochondrial master graph，MMG）。摘要报告的水稻和拟南芥 MMG 长度分别为 346,562 和 358,041 bp，分别包含 9 和 6 条 contig 以及 12 和 8 条连接（links），并可进一步拆分为 6 和 3 个最小主环（minimum master circles）与 4 和 2 个最小次环（minimum secondary circles）。这篇文献仅查阅了摘要，未打开全文。

## 组装器输出什么

不同组装器对组装图路径的处理方式并不一致。据 Jin 等（2020，全文）摘要所述，GetOrganelle 会筛选并理顺组装图，生成环状细胞器基因组的所有可能构型（“filters and disentangles the assembly graph, and produces all possible configurations of circular organelle genomes”）。该文正文还提到，工具会输出带标记的组装图，方便用户进行人工补全与校正（“labeled assembly graphs for user-friendly manual completion and correction”）。

Oatk（Zhou 等 2025，全文）采用一种新的搜索方法，在组装图中寻找支持度最高的路径（“leverages a new search method to find the best supported path through the assembly graph”）。该文还探讨了 195 种植物的结构复杂性与异质性。

![Oatk 得到的线粒体基因组结构：代表性线粒体基因组的组装图、重复序列间距、基因数统计与小环读段计数。](../figures/verified_20261224/oatk2025_fig3_mitogenome_assembly_graphs.png)

*Oatk 得到的线粒体基因组结构：代表性线粒体基因组的组装图、重复序列间距、基因数统计与小环读段计数。* Zhou C, Brown M, Blaxter M 等（2025），*Genome Biology* 26，Fig. 3。[doi:10.1186/s13059-025-03676-6](https://doi.org/10.1186/s13059-025-03676-6)。许可：CC BY 4.0；原样转载，未改动。

PMAT 的 README 记录了备选的 `graphBuild` 模式：当 `autoMito` 无法生成组装图（“fails to generate the assembly graph”）时，可用该命令手动选择组装种子（“you can use this command to manually select seeds for assembly”）。我们尚未运行过该模式。

针对葡萄材料，Hou 等（JIPB 2025，全文）在补充材料中收录了图 S1，原题为“Figure S1. Pan-chloroplast structure from 33 *Vitis* accessions generated using Bandage”，展示了使用 Bandage 绘制的 33 份葡萄属（*Vitis*）材料泛叶绿体结构。这是葡萄中的图可视化实例，而非新组装器。

## 查看组装图

交互查看组装图可借助 Bandage 完成。Wick 等（2015，全文）在论文中将其界定为从头基因组组装的交互式可视化工具（“interactive visualization of de novo genome assemblies”）。该工具的英文全称“a Bioinformatics Application for Navigating De novo Assembly Graphs Easily”出自 GitHub 仓库描述与项目主页（https://rrwick.github.io/Bandage/），其 README 正文则将其介绍为允许用户与组装图交互的图形界面程序（“a GUI program that allows users to interact with the assembly graphs”）。前文提到的 JIPB 补充材料，即为 Bandage 应用于 *Vitis* 叶绿体组装图的一个已发表实例。

## 组装图应当报告哪些信息

以下报告建议整理自前文所引 README 与论文。这套清单并非我们实际运行过的流程。对 GetOrganelle 而言，其 README 与论文描述了带标记的组装图，以及环状细胞器基因组的所有可能构型（“all possible configurations of circular organelle genomes”）。对 Oatk 而言，论文描述的是在组装图中搜索支持度最高的路径（“the best supported path through the assembly graph”）。使用 PMAT 时，应记录究竟是 `autoMito` 直接完成，还是改用 `graphBuild` 手动选择了种子，并在线性化路径之外同时保留 GFA/组装图，明确写清选定了哪条路径。

重复序列对及跨重复序列的支持计数，应待打开具体工具的输出文档后按其说明提取。此处不另行杜撰葡萄专用报告格式。据此，图 F2 现已不仅从 PMAT，也从 GetOrganelle 和 Oatk 引出指向图查看的箭头，因为这些工具同样会输出组装图。

## 论断与出处表

下表汇总本章各项论断的原始依据与查阅深度。英文原表见 [03_graphs_conformations.md](03_graphs_conformations.md)。

| 论断 | 出处 | 原文语句或图表 | 查阅范围 |
|---|---|---|---|
| 不应默认将植物线粒体 DNA 视为单一主环 | doi:10.1371/journal.pgen.1008373 | 论文题名 | 全文 |
| 重复序列重组产生亚基因组形式 | doi:10.1146/annurev-arplant-043015-112232 | 第 1 章所引摘要句 | 仅摘要 |
| 月见草（*Oenothera*）线粒体基因组的图模型 | doi:10.1093/nargab/lqac027 | 论文题名 | 全文（PMC8969700） |
| GSAT 构建的水稻与拟南芥（*A. thaliana*）MMG：长度、contig 与连接数、主环与次环数 | doi:10.1093/bib/bbac522 | 前文所引摘要句 | 仅摘要 |
| GetOrganelle 输出所有可能的环状构型与带标记组装图 | doi:10.1186/s13059-020-02154-5 | 摘要与全文流程描述句 | 全文 |
| Oatk 在组装图中搜索支持度最高的路径 | doi:10.1186/s13059-025-03676-6 | 摘要 | 全文 |
| PMAT 中 `graphBuild` 作为 `autoMito` 失败时的备选模式 | https://github.com/bichangwei/PMAT | README | README |
| JIPB 图 S1：用 Bandage 绘制的 33 份 *Vitis* 泛叶绿体结构 | doi:10.1111/jipb.13968 | 图 S1 图注 | 全文（图注）；未按原论文重绘该图 |
| Bandage：从头组装图的交互式可视化工具 | doi:10.1093/bioinformatics/btv383 ; https://rrwick.github.io/Bandage/ ; https://github.com/rrwick/Bandage | 论文题名；项目主页与仓库描述；前文所引 README 简介 | 全文 + README + 仓库描述中记录的主页表述 |
