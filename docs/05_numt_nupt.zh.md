# 5. NUMT 和 NUPT

GSAT 摘要（He 等 2023，第一作者是 He W，不是 Wang；题为 “Master graph: an essential integrated assembly model for the plant mitogenome based on a graph-based framework”，doi:10.1093/bib/bbac522）使用了两类命名：“The nuclear mitochondrial DNA segments (NUMTs)” 与 “The mitochondrial plastid DNA segments (MTPTs)”。本章按来源与所在基因组界定三类片段。NUMT 指核基因组中的线粒体来源片段，NUPT 指核基因组中的质体来源片段，MTPT 指线粒体基因组中的质体来源片段。NUMT 与 NUPT 位于细胞核，MTPT 位于线粒体。

## 定义与近期综述

2026 年 *The Plant Journal* 发表了一篇关于质体来源核 DNA（NUPT）的综述（全文，doi:10.1111/tpj.70685；题为 “Nuclear DNA of plastid origin (NUPTs), neglected driver of genome variation and evolutionary innovation”）。该文摘要这样概括 NUPT 的形成：

> 植物核基因组中含有一类比例可变、通常占比不高的质体来源 DNA 序列，称为 NUPT。与质体起源的内共生事件期间从原始细胞器基因组向细胞核发生的大规模 DNA 与基因转移不同，NUPT 的形成是一个持续过程，并不意味着质体同时丢失 DNA。

同一篇摘要还指出，NUPT 与特定转座子超家族存在偏好性重叠（“show preferential overlap with specific superfamilies of transposable elements”），并在部分非编码 RNA 基因类别中持续富集（“consistently enriched among certain classes of non-coding RNA genes”）。这两点均属于综述作者的判断。本章直接引用，未对任何基因组重新计算。

## Hou 等（2025）的葡萄统计结果

Hou 等（JIPB 2025，全文）基于 33 份葡萄材料的泛线粒体基因组、泛质体基因组和单倍型解析核基因组，分析了葡萄驯化过程中的核质互作。摘要及正文对应段落均报告：

> 研究检测到广泛的核质互作基因组信号，共包含 212–431 个核线粒体片段（NUMT）与 95–205 个核质体片段（NUPT）。结果显示，NUMT 受到强选择且在栽培葡萄中更为丰富，NUPT 则在野生葡萄中占主导。

作者通过 GWAS 鉴定出 84 个线粒体-核互作候选基因，其中包括 *PFD1*。原文还报告，NUMT 附近分布的核质互作基因显著多于基因组其他区域（“there are significantly more cytonuclear interaction genes near NUMTs than in other genomic regions”）。

![葡萄中 NUMT 与 NUPT 的特征：四个葡萄群体中的长度与数量分布，以及它们在核染色体上的位置。](../figures/verified_20261224/cytonuclear2025_fig3_numt_nupt.png)

*葡萄中 NUMT 与 NUPT 的特征：四个葡萄群体中的长度与数量分布，以及它们在核染色体上的位置。* Hou S, Xu X, Dong Y 等（2025），*Journal of Integrative Plant Biology* 67，Fig. 3。[doi:10.1111/jipb.13968](https://doi.org/10.1111/jipb.13968)。许可：CC BY 4.0；原样转载，未改动。

在葡萄之外，Oatk 论文（Zhou 等 2025，摘要）将“细胞器间的 DNA 交换”（“DNA exchange between organelles”）列为 195 种植物分析所得的认识之一。这是 Oatk 的跨物种观察，不能当作葡萄计数。

上述 GSAT 摘要（He 等 2023，仅阅读了摘要）显示，NUMT 的影响在不同物种间存在差异。在拟南芥中，NUMT 强烈影响线粒体基因组同源结构的频率评估（“strongly affected the frequency evaluation of the homologous structures in the mitogenome”）；但后半句随即注明 “while the effects of NUMTs in rice were relatively weak”，即水稻中 NUMT 的影响相对较弱。两半句应合并理解，不能写成 NUMT 在各物种中的影响都一样强。同一篇摘要还指出，MTPT 对 MMG 评估没有影响（“had no effects on the assessment of the MMGs”）。

## 区分核内转移片段与组装假象

核基因组中真实存在的 NUMT 或 NUPT 属于生物学转移，混入细胞器组装结果中的核来源 contig 则是组装假象。两者性质不同。此处查阅的论文与 README 仅记录软件层面的过滤做法，并未包含我们针对葡萄实际运行过的流程。

在图组装器方面，Oatk README 建议将 `-c` 设为核覆盖度的 5–10 倍，以过滤核基因组与 NUMT（原文称 “filter out the nuclear genome and numts”，见第 2 章）。GetOrganelle 则直接对组装图进行过滤与解缠（见第 2、3 章）。MitoHiFi 在植物中存在明确限制。其 README 称可将 NUMT 与真正的线粒体基因组 contig 区分开（“Identify and separate NUMTS … from genuine mitogenome contigs”，见第 2 章），但同一份 README 第 6 节原话写明 “MitoHiFi is still not optmized to assemble a plant mitochondria or chloroplast”。该工具的 `-a plant` 参数仅用于配合 `-c` 对已有的植物细胞器 contig 收尾，配套论文（PMC10354987）也指出植物样本上的结果因情况而异（“outcomes may vary”）。因此，MitoHiFi 不能直接替代上述植物图组装器的过滤步骤。

上述任一过滤方案对某一份具体葡萄（*Vitis*）数据是否足够，目前仍标为 **[待确认]**。

## 论断与出处对照表

英文原表见 [05_numt_nupt.md](05_numt_nupt.md)。

| 论断 | 出处 | 引述原句或图表 | 实际阅读范围 |
|---|---|---|---|
| NUPT 是质体来源的核 DNA；其形成持续发生，未必伴随质体 DNA 丢失 | doi:10.1111/tpj.70685 | 上文引述的摘要原句 | 全文（PMC12863932） |
| NUPT 与特定转座子超家族存在偏好性重叠，并在部分非编码 RNA 类别中持续富集（综述结论） | doi:10.1111/tpj.70685 | 摘要 | 全文 |
| 33 份 *Vitis* 材料中检出 212–431 个 NUMT 与 95–205 个 NUPT；NUMT 在栽培葡萄中更丰富，NUPT 在野生葡萄中占主导 | doi:10.1111/jipb.13968 | 上文引述的摘要与正文原句 | 全文 |
| GWAS 鉴定出 84 个线粒体-核互作候选基因（含 *PFD1*）；NUMT 附近分布的此类基因显著更多 | doi:10.1111/jipb.13968 | 摘要 | 全文 |
| Oatk 论文报告了 195 种植物中关于细胞器间 DNA 交换的认识 | doi:10.1186/s13059-025-03676-6 | 摘要 | 全文 |
| GSAT 摘要中的 NUMT / MTPT 命名与定义；NUMT 在拟南芥中强烈影响同源结构频率估计，在水稻中影响较弱；MTPT 不影响 MMG 评估 | doi:10.1093/bib/bbac522 | 上文引述的摘要原句 | 仅摘要 |
| MitoHiFi README 记载了 NUMT 分离功能，但同一份 README 第 6 节写明该工具 “still not optmized to assemble a plant mitochondria or chloroplast”；`-a plant` 需配合 `-c` 为已有 contig 收尾；论文指出植物 “outcomes may vary”；不能直接替代植物图组装器的过滤步骤 | doi:10.1186/s12859-023-05385-y ; https://github.com/marcelauliano/MitoHiFi | 第 2 章引述的 README 第 6 节及论文原句 | 全文（PMC10354987）+ README，2026-11-15 CST 重新核阅 |
