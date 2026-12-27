# 6. 异质性和 RNA 编辑

我们未从 2017 年 NOVOPlasty 组装论文或 Oatk 2025 年摘要中摘录通用的教科书式“异质性”定义。下文沿用 2019 年 NOVOPlasty 异质性论文（Dierckxsens、Mardulyn 和 Smits；EuropePMC 收录年份为 2020 年，README 标注为 2019 年；doi:10.1093/nargab/lqz011，PMC7671380）给出的操作含义。该文方法用于检测线粒体和叶绿体基因组中的个体内多态性，并分析多态位点之间的连锁（原文：“detects intra-individual polymorphisms within mitochondrial and chloroplast genomes … and looks for linkage among polymorphic sites”）。这一操作口径贯穿本节讨论。更宽泛的生物学定义尚缺直接引文，在从专门查阅的文献中引述定义原句之前，仍记为 **[待确认]**。

NOVOPlasty 的 GitHub README（https://github.com/ndierckx/NOVOPlasty）将其称为细胞器组装器与异质性检测器（“The organelle assembler and heteroplasmy caller”）。同一文档的“Cite”一节明确要求，凡启用异质性或变异检测选项，均应同时引用两篇文献（“If you use the heteroplasmy or variance calling option, please cite both articles”），并将 2017 年组装论文（doi:10.1093/nar/gkw955）与 2019/2020 年异质性论文（doi:10.1093/nargab/lqz011）一并列出。2017 年论文仅讨论基因组组装。它不能单独充当异质性检测模块的引用依据。

README 的“Heteroplasmy”一节规定了基于 MAF 参数的分步流程。用户须先在不设置 MAF 的条件下完成基因组组装，随后将组装序列同时作为 reference 与 seed 输入，并将 MAF 设在 0.007–0.49 区间内（原文注明“0.01 will detect heteroplasmy of >1%”）。设定 MAF 为 0.01 时能否实际检出，仍受测序深度制约。这一判断出自本仓库推断，README 原文并未提及。

在更广泛的植物类群中，Oatk（Zhou 等 2025，全文，doi:10.1186/s13059-025-03676-6）将异质性列入 195 种植物组装结果的“insights”之中。核基因修复机制同样相关。Gualberto 和 Newton（2017，摘要，doi:10.1146/annurev-arplant-043015-112232）将核修复功能缺失与异位重组增加、基因组不稳定和异质性联系起来（原文：“increased ectopic recombination, genome instability, and heteroplasmy”）。

如第 5 章所述，GSAT 摘要（He 等 2023，作者姓 He，非 Wang）报告称，拟南芥中的 NUMT 强烈影响了线粒体基因组同源结构的频率评估（原文：“strongly affected the frequency evaluation of the homologous structures in the mitogenome”）。该研究关注的是结构频率估计。短读长数据中被判为异质性的低频 SNP 是否同样可能源自 NUMT 或 NUPT，GSAT 并未直接回答，此处标为 **[待确认]**。

我们尚未查阅专门汇总葡萄异质性频率的表格。在读到提供具体数值的文献之前，任何葡萄异质性比例均记为 **[待确认]**。

![异质性随细胞分裂而分离，直到后代细胞变为同质。](../figures/verified_20261224/S10_inheritance2025_fig3_heteroplasmy_segregation.png)

*异质性随细胞分裂而分离，直到后代细胞变为同质。* Chung KP（2025），*Plant Physiology*，Fig. 3。[doi:10.1093/plphys/kiaf168](https://doi.org/10.1093/plphys/kiaf168)（PMC12079397）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

在预测植物细胞器 C-to-U（以及部分植物支系中的 U-to-C）RNA 编辑方面，PREPACT 3.0 论文（Lenz、Hein 和 Knoop 2018，全文，doi:10.1186/s12859-018-2244-9，PMC6029061）给出了直接表述：

> “植物叶绿体和线粒体的基因表达受 RNA 编辑影响。大量 C-to-U 转换，并在部分植物支系（some plant clades）中伴随反向 U-to-C 替换，改变了细胞器基因组编码的遗传信息。”（原文：“Gene expression in plant chloroplasts and mitochondria is affected by RNA editing. Numerous C-to-U conversions, accompanied by reverse U-to-C exchanges in some plant clades, alter the genetic information encoded in the organelle genomes.”）

PREPACT 2.0 论文（Lenz 和 Knoop 2013，全文）同样提到，某些植物的线粒体和叶绿体中存在多达数千个靶向 C-to-U 与 U-to-C 替换（原文：“up to thousands of targeted C-to-U and U-to-C substitutions in mitochondria and chloroplasts of certain plants”）。反向 U-to-C 编辑不可默认推广到所有植物。就葡萄而言，Picardi 等（2010，全文，doi:10.1093/nar/gkq202，PMC2919710）在线粒体 tRNA 和 II 类内含子中报告了 44 个额外编辑修饰，具体为“38 C-to-U and 6 U-to-C”。作者同时指出，由 Solexa/Illumina 读段检出的一部分非典型编辑位点未获得 SOLiD 读段支持，而另一处紧邻反密码子的 U-to-C 替换得到了 SOLiD 数据支持。至于葡萄属（*Vitis*）质体中是否存在 U-to-C 编辑，已查阅文献并未确立，目前仍为 **[待确认]**。

**PREP-Mt**（Mower 2005，全文，doi:10.1186/1471-2105-6-96，PMC1087475）以“PREP-Mt: predictive RNA editor for plant mitochondrial genes”为题发表。该文摘要专门讨论植物线粒体蛋白编码基因中 C-to-U RNA 编辑位点的识别（原文：“C to U RNA editing sites in plant mitochondrial protein-coding genes”）。

上述工具均基于细胞器序列预测或编目 RNA 编辑位点。我们并未实际运行这些工具。PREP-Mt 摘要提出，预测对许多序列而言可以减少甚至免去实验测定编辑位点的需求（原文：“could reduce or even eliminate the need for experimental determination of editing sites for many sequences”）。即便如此，面对新的葡萄属（*Vitis*）材料，我们仍将转录组验证视为确认预测位点是否真正发生编辑的检查手段；凡声称预测可在葡萄中替代该验证的说法，均记为 **[待确认]**。

![植物细胞器中的三角状五肽重复（PPR）蛋白与 C→U RNA 编辑。](../figures/verified_20261224/G11_M089_ppr_organelle_rna_editing_PMC13326993_fig1.jpg)

*植物细胞器中的三角状五肽重复（PPR）蛋白与 C→U RNA 编辑。* Wu M, Cai M, Zhai R 等（2026），*Journal of Integrative Plant Biology*，Fig. 1。[doi:10.1111/jipb.70217](https://doi.org/10.1111/jipb.70217)（PMC13326993）。许可：CC BY 4.0；原样转载，未改动。

本节论断与出处对照见下表（英文原表另见 [06_heteroplasmy_rna_editing.md](06_heteroplasmy_rna_editing.md)）：

| 论断 | 出处 | 引述原句或图表 | 实际查阅范围 |
|---|---|---|---|
| NOVOPlasty README：细胞器组装器与异质性检测器；若使用异质性检测功能，须同时引用 2017 年组装论文与 2019/2020 年异质性论文 | https://github.com/ndierckx/NOVOPlasty ; doi:10.1093/nar/gkw955 ; doi:10.1093/nargab/lqz011 | README“Cite”一节，见上文引述 | README（12,323 字节）+ 2017 年全文 + 2019/2020 年摘要（PMC7671380） |
| 2019/2020 年论文：检测线粒体与叶绿体基因组中的个体内多态性，并分析多态位点间的连锁 | doi:10.1093/nargab/lqz011 | 摘要原句，见上文引述 | 摘要（EuropePMC 收录年份 2020 年；README 标注 2019 年） |
| 官方异质性检测流程：先不设 MAF 完成组装，再将组装结果同时作为 reference 与 seed 并设 MAF 为 0.007–0.49（“0.01 will detect heteroplasmy of >1%”）；0.01 能否检出取决于测序深度（本仓库推断） | https://github.com/ndierckx/NOVOPlasty | README“Heteroplasmy”与 MAF 说明 | README |
| Oatk 论文在 195 种植物结果中讨论异质性 | doi:10.1186/s13059-025-03676-6 | 摘要 | 全文 |
| 部分核修复活性缺失会增加异位重组、基因组不稳定与异质性 | doi:10.1146/annurev-arplant-043015-112232 | 摘要 | 仅摘要 |
| RNA 编辑：存在大量 C-to-U 转换，部分植物支系中伴随反向 U-to-C 替换 | doi:10.1186/s12859-018-2244-9 | 见上文引述原句 | 全文（PMC6029061） |
| PREP-Mt 预测植物线粒体蛋白编码基因中的 C-to-U 位点 | doi:10.1186/1471-2105-6-96 | 标题 / 摘要 | 全文（PMC1087475） |
| 葡萄属（*Vitis*）线粒体中的 U-to-C 编辑 | doi:10.1093/nar/gkq202 | tRNA 与 II 类内含子中 44 个额外修饰里包含“38 C-to-U and 6 U-to-C” | 全文（PMC2919710），查阅于 2026-11-27 CST；葡萄属（*Vitis*）质体中为 **[待确认]** |
| 短读长低频“异质性”SNP 与 NUMT/NUPT 的区分 | 无 | 无 | 未被 GSAT 的结构频率结果确立；**[待确认]** |
| 葡萄异质性比例的具体数值 | 无 | 无 | 未查阅；**[待确认]** |
