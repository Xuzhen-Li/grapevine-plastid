# 9. 细胞器泛基因组和群体数据

本章说明细胞器基因组如何用于泛基因组构建与群体遗传分析。所有内容均限定在已发表文献实际描述的方法范围内，不额外编造葡萄细胞器泛基因组流程。下文用作群体标记的叶绿体多态性仅表示序列类型；将其解读为葡萄属（*Vitis*）的母系谱系，在第 7 章补齐原文依据前仍标为 **[待确认]**。

## 已发表的 *Vitis* 细胞器泛基因组

Hou 等（JIPB 2025，全文；doi:10.1111/jipb.13968）基于 33 份长读长组装构建了泛线粒体基因组和泛质体基因组（第 8 章）。所得图结构包括 Grapepan_mt v.1.0（全长 1.28 Mb，约相当于单份线粒体基因组的两倍，含源自参考序列 Bmng 的 144 个片段）与 Grapepan_cp v.1.0（全长 138 kb，原文称“about the same size as a single plastid genome”，即与单份质体基因组大小相近，含 31 个片段）。研究者将这些细胞器图结构与单倍型解析的核基因组结合，统计 NUMT 与 NUPT，并开展核质互作的 GWAS（第 5 章）。该文图 S1 展示了用 Bandage 绘制的泛叶绿体结构。

![葡萄群体的泛线粒体基因组与结构变异：(A) 葡萄泛线粒体基因组的环形展示；(B) 33 份葡萄属材料的系统发育树与线粒体基因组成。](../figures/verified_20261224/cytonuclear2025_fig1_grape_pan_mitogenome.png)

*葡萄群体的泛线粒体基因组与结构变异：(A) 葡萄泛线粒体基因组的环形展示；(B) 33 份葡萄属材料的系统发育树与线粒体基因组成。* Hou S, Xu X, Dong Y 等（2025），*Journal of Integrative Plant Biology* 67，Fig. 1。[doi:10.1111/jipb.13968](https://doi.org/10.1111/jipb.13968)。许可：CC BY 4.0；原样转载，未改动。

后续项目若要在公开 HPC 上复现同类工作，该文可见的方法级环节有四步：为每份材料完成长读长细胞器组装、将 33 份细胞器基因组构建为并集或图结构、比对核长读长或核组装以检测 NUMT 和 NUPT，以及执行关联检验。确切的软件版本和参数应直接查阅该文 Methods（已打开全文）。本章不抄录未经复现的命令行，也不包含任何私有实验室目录。

Hou 等论文的 Materials and Methods（PMC 全文）列出的是该项 33 份材料组装实际采用的工具组合，而非普适推荐方案：

> “First, the long-read sequencing data were compared with the reference mitochondrial genome *Vitis vinifera* (NC_012119.1) using minimap2 v2.26 (Li, 2021), and the mapped reads were subsequently extracted to assemble the mitochondrial genome with Flye v2.9.2-b1786 (Kolmogorov et al., 2019). A similar strategy as the mitochondrial assembly was employed for assembling the plastid genomes. The pan-genomes of the grapevine mitochondrial genome and plastid genome were constructed in minigraph-0.13 (r397) with an incremental graph generation mode … Mitochondrial and plastid genomes were annotated with the Geseq tool (Tillich et al., 2017) … The forward repeats, reverse repeats and palindromic repeats within the 33 grapevine mitochondrial genomes were identified using REPuter (Kurtz et al., 2001) … NUCmer v3.1 (Kurtz et al., 2004) was used for the collinearity analysis of the 13 grape mitochondrial genomes, and the results were visualized using Mummerplot (Marçais et al., 2018).”

同一篇 Methods 的群体遗传小节对 100 份重测序材料依次使用 BWA v0.7.17-r1188 比对、SAMtools v1.13 转换、GATK v4.2.3.0 检测变异，并以 GLnexus v1.2.7（DeepVariantWGS 配置）合并。该流程保留深度（DP）大于 2 且最大缺失率小于 0.1 的 SNP 与 INDEL，再用 VCFtools v0.1.16 按 1,000 bp 窗口、500 bp 步长估算 π 和 *F*<sub>ST</sub>。Bandage 仅见于图 S1 和图 S2 的图注（第 3 章），未出现在上文引用的组装 Methods 段落中。

上述两段 Methods 所列全部工具名称与版本号，均已对照重新打开的 JIPB 2025 全文（PMC12498075，2026-11-15 CST 复核）逐条核实。组装与注释段落中有三款软件未给出版本号：注释工具在 Methods 原文中拼作“Geseq”[sic]（Tillich 等，2017；该论文题名写作“GeSeq”），REPuter（Kurtz 等，2001）仅列明了“Edit distance”为 3、“Minimal Repeat Size”为 30 bp 的参数，Mummerplot（Marçais 等，2018）同样未标注版本。同篇 Methods 另设的 GWAS 小节使用的是 GATK v.4.2.6.0、Fastp v.0.23.4、Picard v2.23.0 与 GEMMA v.0.98.3。这些版本专属于 GWAS 流程，不得混入前文 100 份细胞器重测序小节。

本仓库附带的 wrapper 脚本仅打印 README 示例。它们并非面向葡萄调参的细胞器分析命令，也未实际运行（UNRUN）。

## 解读细胞器泛基因组与群体数据时的工作假设

上节仅概括 Hou 等已发表的做法，并不构成通用的葡萄属细胞器群体分析流程。将细胞器基因组视作单倍型泛基因组或群体遗传标记时，常见解读依赖五条工作假设。下文逐条列出仅供核查，并非断定它们在葡萄属（*Vitis*）中均已成立。

1. 常规解读以单亲（常常为母系）遗传为前提。第 7 章已记录 Birky（2001，摘要；doi:10.1146/annurev.genet.35.102401.090231）关于单亲遗传与重组减少的讨论，以及一篇 2026 年 *J. Exp. Bot.* 综述在其所讨论的被子植物案例中将细胞器视作母系遗传的写法。葡萄属（*Vitis*）质体或线粒体是否严格母系遗传，目前仍为 **[待确认]**（第 7 章）。在补齐原文依据前，本章中的叶绿体或线粒体类型均不可直接读作母系谱系。

2. 单倍型常被当作无重组谱系处理，前提是重组极少或不存在。Birky（2001，摘要；doi:10.1146/annurev.genet.35.102401.090231）将“reduced recombination”列为细胞器基因区别于核基因的特征之一，但重组减少并不等于无重组。Gualberto 与 Newton（2017，摘要；第 6 章；doi:10.1146/annurev-arplant-043015-112232）指出，核修复功能缺失会导致“increased ectopic recombination, genome instability, and heteroplasmy”。Woloszynska（2010，*J. Exp. Bot.*，刊期 2010 年，在线发表于 2009 年 12 月 8 日；摘要，EuropePMC 2026-11-15 CST 查阅；doi:10.1093/jxb/erp361）综述植物线粒体异质性时写道：“Heteroplasmy is described as the evolutionary strategy of uniparentally inherited plant mitochondrial genomes which do not undergo sexual recombination”，随后又指出：“Alternative mitochondrial genomes may recombine, yielding new mtDNA variants.” 某一份具体的葡萄属（*Vitis*）细胞器数据集能否按无重组谱系对待，仍标为 **[待确认]**。

3. 另一条工作假设是异质性低到可以忽略，或已在模型中显式刻画。Woloszynska（2010，摘要；doi:10.1093/jxb/erp361）将异质性定义为“the coexistence of divergent mitochondrial genotypes in a cell”，并将植物线粒体异质性称为“a common situation in plants”，包含主基因组与亚化学计量的 sublimons。第 6 章已写明本项目未打开葡萄特异的异质性频率表，任何关于葡萄异质性比例的说法均为 **[待确认]**。为每份材料只输出单一单倍型的分析，实质上假定异质性可忽略或已处理；本章不作此断定。

4. Hou 等（JIPB 2025；doi:10.1111/jipb.13968；PMC12498075，此前已打开并于 2026-11-15 CST 复核）文中的拷贝数与覆盖度过滤分属不同小节，不能读成同一套流程。识别候选 NUMT 与 NUPT 时，Methods 部分依据测序深度判断，公式原文为“the theoretical value of the depth of the NUMTs region = average depth of the nuclear genome + average depth of the mitochondrial genome”，NUPT 则对应核与叶绿体平均深度之和，随后在 IGV 中核查 HiFi 读段。这一识别步骤与下文各项变异过滤彼此独立。

   计算 π 与 *F*<sub>ST</sub> 的群体遗传小节以“Vs”线粒体基因组作为 SNP 和 INDEL 检测参考，保留“SNPs and INDELs with depths (DP) greater than 2 and maximum missing rates less than 0.1”。该小节未对进入 π 与 *F*<sub>ST</sub> 计算的变异设定深度上限，也未设置 NUMT 过滤。其中 DP 大于 2 指 INFO 还是 FORMAT 字段，仍标为 **[待确认]**。细胞器覆盖度通常较高，这一阈值在实践中可能几乎不起过滤作用，不宜照搬为复现参数（本仓库推断）。

   同一小节按“with a 1,000-bp sliding window and 500-bp steps”计算 π 与 *F*<sub>ST</sub>。相邻窗口因此重叠一半，彼此并不独立（本仓库说明；原文未讨论此相关性）。选择清除区间的判据原文如下：“the top F<sub>ST</sub> must be greater than 0.1, and the π<sub>wild</sub>/π<sub>cul</sub> ratio must be greater than 1 based on common SNPs in the grape mitogenomes.” 这两个门槛属于 Methods 直接给出的经验阈值，正文未作推导。

   1.5 倍平均深度上限、至少 4 条读段支持、MAF ≥ 0.05 及 missing < 0.2 四条规则，仅出现在同篇 Methods 单独的 GWAS 小节中。该小节原文写道：“To eliminate the risk of false positives arising from the presence of multiple copies, we assessed the depth of coverage for each mitochondrial variant and compared it to the average depth across the whole mitochondrial genome. Variants with coverage depths exceeding 1.5 times the mean depth were excluded (Lian et al., 2024).” 文中将 1.5 倍阈值引自 Lian 等（2024，*Molecular Biology and Evolution*，doi:10.1093/molbev/msae028；PMC10875325，Methods 于 2026 年 11 月 27 日 CST 查阅），其 Methods 原句为：“Sites with depth values larger than 1.5 times the average depth were discarded. In addition, mitochondrial SNPs covered by fewer than 4 reads were filtered.” 由此可见，JIPB 论文沿用了该文的线粒体变异过滤规则。同一 GWAS 小节还“filtered out mitochondrial SNPs that were supported by fewer than four reads”，并用 PLINK 按“High-quality variants … using PLINK with MAF ≥ 0.05 and missing < 0.2”获得高质量变异。缺失率 0.2 仅属于 GWAS 小节，不能与 π 和 *F*<sub>ST</sub> 所用的 0.1 混写。如上节所述，GWAS 小节使用 GATK v.4.2.6.0，100 份材料重测序段落则使用 GATK v4.2.3.0。

   将覆盖度与拷贝数视为该文过滤步骤一部分的说法，属于本仓库推断：它仅适用于上述 NUMT/NUPT 识别步骤及 GWAS 小节，不可理解为 π 与 *F*<sub>ST</sub> 分析同样执行了 GWAS 的深度上限过滤。

5. 对单倍体细胞器基因组运行二倍体基因型分型器时，所采用的二倍体基因型模型可能产出杂合位点，这类杂合信号可能反映异质性或 NUMT。该解读属于本仓库推断，并非 JIPB Methods 原文陈述。

## 群体尺度的叶绿体变异

多项早期工作以叶绿体多态性作为群体标记：Arroyo-García 等（2006，摘要；doi:10.1111/j.1365-294x.2006.03049.x）讨论栽培葡萄的多次起源；Tabidze 等（2014，摘要；doi:10.20870/oeno-one.2014.48.2.1568）发表 11 个品种、四个单倍型组的完整质体基因组；2018 年 PLOS ONE（全文）考察野生葡萄（sylvestris）叶绿体型；IJMS 2026（全文；doi:10.3390/ijms27031583）在 409 个品种中报告 93 个质体 SNV（第 8 章）。这四项研究均将质体用作群体遗传标记，而非构建泛基因组图。

陆地植物线粒体方面，Wu 等（2022，摘要；doi:10.1111/jse.12655）指出，当时完整发表的陆地植物线粒体基因组“only around 200 fully sequenced land plant mitochondrial genomes have been published, with many being only draft assemblies”（仅约 200 套，且不少仍为草稿组装），并呼吁在群体水平（“at the population level”）研究结构变异。该表述属于综述建议，并非葡萄数据集。

## 论断与出处对照表

下表与英文版 [09_pangenome_popgen.md](09_pangenome_popgen.md) 保持逐行对应。

| 论断 | 出处 | 原文引用或图表位置 | 已查阅范围 |
|---|---|---|---|
| 源自 33 份 *Vitis* 长读长组装的 Grapepan_mt v.1.0（1.28 Mb）与 Grapepan_cp v.1.0（138 kb） | doi:10.1111/jipb.13968 | 第 8 章引用的正文段落；Fig. 1A；Figs S1、S2 | 全文 |
| 上述资源与单倍型解析的核基因组结合，用于研究 NUMT、NUPT 及核质互作 GWAS | doi:10.1111/jipb.13968 | 摘要 | 全文 |
| 利用叶绿体 DNA 多态性论证栽培葡萄的多次起源 | doi:10.1111/j.1365-294x.2006.03049.x | 论文标题 | 仅摘要 |
| 11 个品种的完整质体基因组归入四个单倍型组 | doi:10.20870/oeno-one.2014.48.2.1568 | 摘要 | 仅摘要 |
| 409 个品种中的 93 个质体 SNV | doi:10.3390/ijms27031583 | 第 8 章引用的结果部分 | 全文 |
| JIPB 2025 Methods 中用于 33 份细胞器组装与 100 份重测序分析的工具 | doi:10.1111/jipb.13968 | 上文引用的 Methods 原句 | 全文（PMC12498075，2026-11-15 CST 重新打开） |
| 本仓库中的 wrapper 脚本属于面向葡萄调优的细胞器命令 | 无 | 无 | 仅为 README 示例且未运行；**未主张成立** |
| 综述观点：完整陆地植物线粒体基因组数量较少，结构变异亦应在群体水平开展研究 | doi:10.1111/jse.12655 | 摘要 | 仅摘要 |
| 解读细胞器泛基因组与群体数据时的工作假设：单亲遗传（*Vitis* 中为 [待确认]，第 7 章）；重组减少或无有性重组，但植物线粒体重组与异质性仍可能发生；异质性低或已建模（葡萄异质性比例为 [待确认]，第 6 章）；覆盖度与拷贝数过滤分属 JIPB 论文不同小节（见后续各行） | doi:10.1146/annurev.genet.35.102401.090231 ; doi:10.1146/annurev-arplant-043015-112232 ; doi:10.1093/jxb/erp361 ; doi:10.1111/jipb.13968 | 上文引用的摘要原句及 JIPB Methods 原句 | Birky 与 Gualberto 摘要（此前已打开）；Woloszynska 2010 摘要（EuropePMC，2026-11-15 CST）；JIPB Methods（PMC12498075，2026-11-15 CST 复核） |
| JIPB 群体遗传小节：以“Vs”线粒体基因组为参考；保留 DP > 2 且缺失率 < 0.1 的 SNP/INDEL；按 1,000-bp 窗口、500-bp 步长计算 π 与 F_ST；该分析未描述深度上限或 NUMT 过滤 | doi:10.1111/jipb.13968 | 假设 4 中引用的 Methods 原句 | 全文（PMC12498075）。DP > 2 属 INFO 还是 FORMAT 仍为 [待确认]。窗口重叠属于本仓库说明。 |
| JIPB 选择清除判据：基于葡萄线粒体常见 SNP，top F_ST > 0.1 且 π_wild/π_cul > 1；属于 Methods 中的经验阈值，正文未推导 | doi:10.1111/jipb.13968 | “the top F_ST must be greater than 0.1, and the π_wild/π_cul ratio must be greater than 1 based on common SNPs in the grape mitogenomes.” | 全文（PMC12498075） |
| 仅限 JIPB GWAS 小节：1.5× 平均深度上限（引自 Lian 等 2024，其 Methods 规则一致）；≥4 条支持读段；PLINK MAF ≥ 0.05 且缺失率 < 0.2；GATK v.4.2.6.0 | doi:10.1111/jipb.13968 | 假设 4 中引用的以“To eliminate the risk of false positives…”起首的 Methods 原句 | 全文（PMC12498075）。Lian 等 2024（doi:10.1093/molbev/msae028）Methods，2026-11-27 CST 查阅（PMC10875325）。 |
| 覆盖度与拷贝数属于该文 NUMT 识别及 GWAS 过滤的一部分，不属于 π / F_ST 过滤条件 | 无 | 无 | 本仓库推断，已在假设 4 中注明；并非论文原句 |
| 以二倍体模型对单倍体细胞器分型，可能因异质性或 NUMT 产生杂合位点 | 无 | 无 | 本仓库推断，已在假设 5 中注明 |
| JIPB 2025 Methods 中 33 份组装与 100 份重测序分析的工具版本，含 REPuter 参数、GLnexus DeepVariantWGS 配置及 DP / 缺失率过滤条件 | doi:10.1111/jipb.13968 | 上文引用并核对的 Methods 原句 | 全文（PMC12498075，2026-11-15 CST 重新打开） |
