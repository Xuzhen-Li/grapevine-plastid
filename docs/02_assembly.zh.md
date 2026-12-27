# 2. 按数据类型看组装软件

本章列出的命令均直接摘自文末论断与出处表所载的工具 README 或原始论文，未在本机实际运行。

## 短读长（Illumina）质体组装

**GetOrganelle**（Jin 等 2020，*Genome Biology*，全文）在论文摘要中概括了其核心组装策略：

> “GetOrganelle is a state-of-the-art toolkit to accurately assemble organelle genomes from whole genome sequencing data. It recruits organelle-associated reads using a modified ‘baiting and iterative mapping’ approach, conducts de novo assembly, filters and disentangles the assembly graph, and produces all possible configurations of circular organelle genomes. For 50 published plant datasets, we are able to reassemble the circular plastomes from 47 datasets using GetOrganelle. GetOrganelle assemblies are more accurate than published and/or NOVOPlasty-reassembled plastomes as assessed by mapping. We also assemble complete mitochondrial genomes using GetOrganelle.”

全文进一步说明，主脚本整合了 Bowtie2、BLAST 与 SPAdes，先以种子序列启动，再将比对到种子的读段当作“baits”。其 GitHub README（https://github.com/Kinggerm/GetOrganelle，2026 年 11 月 15 日 CST 打开）将该工具描述为面向浅层基因组测序（genomic skimming）数据的细胞器组装流程（原文写作 “assemblies organelle genome from genomic skimming data”）。文档提醒用户升级至 1.7.5+ 版本，以修复自环（self-loop）顶点拷贝数估计的缺陷，并给出植物质体（embplant）的示例命令：

```
get_organelle_from_reads.py -1 forward.fq -2 reverse.fq -o plastome_output -R 15 -k 21,45,65,85,105 -F embplant_pt
```

组装植物线粒体时，同一 README 将预设切换为 `-F embplant_mt`（并给出 `-P 1000000` 示例），同时附带明确警示：“embplant_mt mode was not tested in the GetOrganelle paper due to the complexity of plant mitogenomes and the defects of short reads.” 就输入格式而言，`get_organelle_from_reads.py` 面向 Illumina 双端或单端 fastq 文件，文档建议使用已去接头、未再做质量控制的原始读段。

**NOVOPlasty**（Dierckxsens、Mardulyn 和 Smits 2017，全文，doi:10.1093/nar/gkw955）用于从全基因组数据中从头组装细胞器基因组。其 GitHub README（https://github.com/ndierckx/NOVOPlasty，标题为 “version 4.3.3”）自称 “The organelle assembler and heteroplasmy caller”，给出的调用命令如下：

```
perl NOVOPlasty4.3.1.pl -c config.txt
```

本仓库 wrapper 沿用了旧版 README 示例中的 4.3.1 命令，而 2026 年 11 月 15 日 CST 打开的 README 标题已标注为 version 4.3.3。因此，wrapper 中的 `NOVOPlasty4.3.1.pl` 仅作示例脚本名看待，不代表 4.3.1 是当前最新版本。同一 README 明确了三项输入与流程要求：其一，目前仅支持双端读段（“For the moment only paired end reads are supported”）；其二，切勿对读段做过滤或质量修剪（“DO NOT filter or quality trim the reads!!!”），只需去除接头；其三，组装植物线粒体须设置 `Type = mito_plant`，并遵循文档指令，先完成叶绿体组装再组装线粒体（“You have to assemble the chloroplast before you assemble the mitochondria of plants!”）。异质性检测（heteroplasmy caller）为独立选项，使用时须引用 2019/2020 年对应论文（doi:10.1093/nargab/lqz011；详见第 6 章）。

**Freudenthal 等（2020，全文）**在模拟与真实数据集上系统评测了叶绿体组装工具。他们在 “Guidelines for the end-user” 一节中提出如下建议：

> “Given these results, our recommendation is to use GetOrganelle as a default option for chloroplast assemblies. If GetOrganelle does not produce a use-able assembly, Fast-Plast is a valid back-up solution that might be successful.”

讨论部分进一步给出了明确结论：“The best performance overall, both on simulated and real data, was achieved by GetOrganelle. Fast-Plast performed nearly as well on most data.” 该评测早于 PMAT（2024）、Oatk（2025）与 HiMT（2025）；后三者主要面向 HiFi 长读长数据，不在 2020 年的排名范围内。

## HiFi 等长读长：线粒体和细胞器组装

**PMAT**（Bi 等 2024，*Horticulture Research*，全文）面向低覆盖度 HiFi 数据的植物线粒体从头组装，论文摘要对其性能总结如下：

> “Here, we present an efficient assembly toolkit (PMAT) for de novo assembly of plant mitogenomes using low-coverage HiFi sequencing data. PMAT has been applied to the de novo assembly of 13 broadly representative plant mitogenomes, outperforming existing organelle genome assemblers in terms of assembly accuracy and completeness. By evaluating the assembly of plant mitogenomes from different sequencing data, it was confirmed that PMAT only requires 1× HiFi sequencing data to obtain a complete plant mitogenome.”

其 GitHub README（https://github.com/bichangwei/PMAT）将适用范围扩展到更广的三代数据：“PMAT is an efficient assembly toolkit for assembling plant mitogenomes using third-generation (HiFi/CLR/ONT) sequencing data. PMAT can also be used to assemble chloroplast genomes or animal mitogenomes.” 文档提供一步式 `autoMito` 模式与 `graphBuild` 模式，本机均未实际运行。针对 CLR 或 ONT 读段，README 规定须先使用 Canu > v2.0 或 NextDenovo 完成组装前纠错（“is required for CLR or ONT sequencing data”）。打开的 README “Version” 一节显示版本号为 1.5.3。

![用 PMAT 组装的四种真双子叶植物线粒体基因组的组装图与比对图（拟南芥、向日葵、苹果、欧洲菟丝子）。](../figures/verified_20261224/pmat2024_fig3_eudicot_mitogenome_graphs.png)

*用 PMAT 组装的四种真双子叶植物线粒体基因组的组装图与比对图（拟南芥、向日葵、苹果、欧洲菟丝子）。* Bi C, Shen F, Han F 等（2024），*Horticulture Research* 11，Fig. 3。[doi:10.1093/hr/uhae023](https://doi.org/10.1093/hr/uhae023)。许可：CC BY 4.0；原样转载，未改动。

**Oatk**（Zhou 等 2025，*Genome Biology* 正式发表，全文；优先引用该正式版而非 2024 年预印本）在摘要中归纳了三项核心组成：

> “Here we introduce a novel tool that employs a syncmer-based assembler for rapid assembly graph construction, integrates a profile-HMM database for robust organelle identification, and leverages a new search method to find the best supported path through the assembly graph. We describe high-quality organelle assemblies for 195 plant species, demonstrating improvements over other methods, and providing multiple insights into structural complexity, heteroplasmy, and DNA exchange between organelles.”

根据 GitHub README（https://github.com/c-zhou/oatk），Oatk 专为利用 PacBio HiFi 数据从头组装复杂植物细胞器基因组而设计（“designed for de novo assembly of complex plant organelle genomes using PacBio HiFi data”），也可用于组装动物线粒体等较简单的细胞器基因组（“can also be used to assemble other simple organelle genomes such as animal mitochondria”）。其文档限定适用于 PacBio HiFi，不覆盖 CLR 或 ONT 读段（另见图 F2）。README 给出的示例如下：

```
oatk -k 1001 -c 30 -t 8 --nhmmscan /bin/nhmmscan -m embryophyta_mito.fam -p embryophyta_pltd.fam -o ddAraThal4 ddAraThal4_organelle.hifi.fa.gz
```

示例中的 `-c 30` 为拟南芥演示参数，并非葡萄的默认值。合理设置覆盖度阈值有助于滤除核基因组序列和 NUMT（“filter out the nuclear genome and numts”）；按文档给出的经验建议，该参数可设为核基因组测序覆盖度的 5–10 倍（“as an empirical instruction, this parameter can be set as 5-10 times the value of nuclear sequence coverage.”）。

![Oatk 得到的质体基因组结构：四个代表性质体基因组的组装图（含拟南芥典型的 LSC-IRa-SSC-IRb 结构）、195 个质体基因组的汇总统计，以及读段自比对图。](../figures/verified_20261224/oatk2025_fig2_plastome_assembly_graphs_v3.png)

*Oatk 得到的质体基因组结构：四个代表性质体基因组的组装图（含拟南芥典型的 LSC-IRa-SSC-IRb 结构）、195 个质体基因组的汇总统计，以及读段自比对图。* Zhou C, Brown M, Blaxter M 等（2025），*Genome Biology* 26，Fig. 2。[doi:10.1186/s13059-025-03676-6](https://doi.org/10.1186/s13059-025-03676-6)。许可：CC BY 4.0；从渲染的文章页面裁出图本身，内容未改动。

**HiMT**（Tang 等 2025，*Plant Communications*，全文）定位为易用的一键式工具集，面向 HiFi 读段的叶绿体与线粒体组装，尤其适用于植物物种（“particularly for plant species”）。摘要指出，该工具可自动估计读段覆盖深度，并采用固定 k-mer 前缀策略降低计算开销，适合在普通笔记本电脑上运行（“automatically estimates read coverage depth and employs a fixed k-mer prefix strategy to minimize computational demands, making it suitable for use on standard laptops”），同时内置图形界面（GUI）与交互式质量报告。论文说明，HiMT 在 GitHub 面向非商业用户免费开放（“is freely available to non-commercial users at https://github.com/tang-shuyuan/HiMT”）。本章打开的 README 给出的常规调用为 `himt assemble -i hifi.fa -o output_dir -t 10`，同时记录了 `-d ONT/CLR` 选项。鉴于论文明确了非商业使用限制，核对许可条款时应将论文与 README 一并参照。

**PMAT2**（2025，全文，doi:10.1002/imt2.70064）定位为图形化的综合细胞器基因组组装工具（“An efficient graphical assembly toolkit for comprehensive organellar genomes”）。摘要说明其适用对象涵盖植物、动物与真菌线粒体基因组以及植物叶绿体基因组（“plant, animal, and fungal mitochondrial genomes, as well as plant chloroplast genome”），即使在约 1 × HiFi 读段下亦可完成组装（“even with approximately 1 × … HiFi reads”）。在 https://github.com/bichangwei/PMAT2 打开的 README 中，安装步骤通过克隆 `https://github.com/aiPGAB/PMAT2` 并运行 `./PMAT --help` 完成。该版本的参数名与 PMAT 不同（README 中 `-t` 指定 seqtype，`-G` 指定 organelles，`-x` 指定 taxo），切勿直接沿用 PMAT 的旧命令。本章仅打开了 bichangwei/PMAT2 的 README，未另行核对 aiPGAB/PMAT2 的独立克隆；此外，该 README 的引用节仍列出 2024 年的 PMAT 论文，引文年份与格式应以正式发表的论文为准。

**MitoHiFi**（Uliano-Silva 等 2023，全文；doi:10.1186/s12859-023-05385-y；PMC10354987）是一套基于 PacBio HiFi 读段组装线粒体基因组的 Python 流程（“a python pipeline for mitochondrial genome assembly from PacBio high fidelity reads”）。“寻找、环化并注释 PacBio 组装中的线粒体基因组”这一表述出自 GitHub 仓库简介（仓库元数据），并非 README 正文。README 正文写明，该流程能够识别并分离核线粒体序列与真正的线粒体 contig（“Identify and separate NUMTS (Nuclear Mitochondrial DNA Sequences) from genuine mitogenome contigs”），并提供 `-a {animal,plant,fungi}` 参数。但在 README 第 6 节（“New parameter for plants!!”）中，作者明言（保留原文拼写 optmized）：“MitoHiFi is still not optmized to assemble a plant mitochondria or chloroplast.” 同段进一步解释，若用户已获得一条认定为植物线粒体或叶绿体的 contig，可配合 `-c` 参数完成收尾（“to finalize your organelle”，即在可环化时进行环化、注释并输出统计），并注明：“To do this, you need to use the parameter **-a plant** when calling the main script mitohifi.py .” 由此可见，`-a plant` 与 `-c` 联用仅面向已有植物细胞器 contig 的收尾与注释，不能据此将 MitoHiFi 视为通用植物细胞器组装器。

正式发表的论文也印证了这一边界。尽管文中说明组装绿色植物（Viridiplantae）线粒体时应传入 `-a plant`（“For the assembly of mitochondrial genomes from Viridiplantae (plants) the parameter -a plant should be called”），但其摘要报告的测试数据集仅包含 368 种后生动物与 6 种真菌。作者在文中直言：“Although MitoHiFi was optimised to assemble metazoan mitochondrial genomes, it has performed well with Fungi where the mitochondrial genomes assembled ranged from 43 to 133 kb (Fig. 2).” 前文亦明确指出 MitoHiFi 并未针对植物或真菌细胞器组装进行优化（“not optimised to assemble plants or fungal organelles”），并续称：“While MitoHiFi can also assemble plant mitochondria and plastid genomes, the outcomes may vary.” 论文将这种结果波动归因于植物细胞器在基因组大小、基因组成与重复序列构成上的显著差异（“significant variations in size, gene content, and repeat composition”），同时指出最终产出完整度取决于基因组组装图的复杂程度（“The final output completeness of these genomes will depend on the complexity of the genome assembly graph.”）。此外，文档所述流程还依赖近缘参考 FASTA 与 GenBank 文件。MitoHiFi 并非植物线粒体或质体图组装器的直接替代品；开展植物细胞器组装时，应优先选用本章及第 3 章介绍的图组装器（PMAT/PMAT2、Oatk、HiMT、GetOrganelle）。

## 长读长质体组装要单独看

Zhou 等（2023，*Molecular Ecology Resources*，全文；doi:10.1111/1755-0998.13787；第一作者为 Zhou W，而非 Wang）在题为 “Plastid Genome Assembly Using Long-read data” 的论文中提出了长读长质体组装流程 ptGAUL（plastid Genome Assembly Using Long-read data）。论文摘要指出：“We generated a pipeline, plastid Genome Assembly Using Long-read data (ptGAUL), to address the problem of plastome assembly using long-read data from Oxford Nanopore Technologies (ONT) or Pacific Biosciences platforms … ptGAUL quickly produces accurate and unbiased assemblies using only ~50× coverage of plastome data.” 选择长读长质体组装方案时应直接参考该研究，切勿假定 Freudenthal 等（2020）的短读长评测排名可直接套用于长读长质体。

ptGAUL 的官方命令应以其 README（https://github.com/Bean061/ptgaul，2026 年 11 月 27 日 CST 阅读）为准。基本调用格式为 `ptGAUL.sh -r [PATH]/[reference_genome]/ -l [PATH]/[long_read_data]`，其中 `-r` 指向近缘物种的质体基因组，`-l` 为长读长数据（fasta、fastq 或 fq.gz）；可选参数包括线程数 `-t`、预期质体大小 `-g`（默认 160000）、大致覆盖度 `-c`（默认 50）、最短读长 `-f`（默认 3000）以及输出目录 `-o`。该流程未在本机运行。前文列出的 Oatk、HiMT 与 PMAT 的 README 命令面向广义细胞器组装，同样不属于 Freudenthal 等（2020）短读长排名的评测对象。

## 论断与出处表

下表与英文版 [02_assembly.md](02_assembly.md) 中的论断与出处表逐条对应。

| 论断 | 来源 | 引用的原句或图表 | 实际阅读材料 |
|---|---|---|---|
| GetOrganelle：诱饵迭代比对（baiting and iterative mapping）、组装图解缠、输出全部环状构型；在 50 套已发表植物数据集中重构 47 套环状质体；亦可组装完整线粒体基因组 | doi:10.1186/s13059-020-02154-5 | 上文引用的摘要原句 | 全文（PMC7488116） |
| GetOrganelle 使用 Bowtie2、BLAST 与 SPAdes；先从种子出发，再以比对读段作诱饵 | doi:10.1186/s13059-020-02154-5 | 全文中的方法与流程段落 | 全文 |
| `get_organelle_from_reads.py` 示例命令、`-F embplant_pt` / `embplant_mt`、Illumina fastq、建议仅去接头的读段、升级至 1.7.5+；`embplant_mt` 模式“was not tested in the GetOrganelle paper” | https://github.com/Kinggerm/GetOrganelle | 上文引用的 README 示例及 embplant_mt 警示原句 | README（21,025 字节），2026-11-15 CST |
| Freudenthal 等推荐将 GetOrganelle 作为叶绿体组装默认方案、Fast-Plast 作为备选；该研究中模拟与真实数据综合表现最佳 | doi:10.1186/s13059-020-02153-6 | 上文引用的 “Guidelines for the end-user” 与讨论原句 | 全文（PMC7520963） |
| NOVOPlasty 从全基因组数据组装细胞器基因组；README v4.3.3 简介；示例脚本名 4.3.1；仅支持双端读段；切勿质量修剪；植物线粒体须在组装叶绿体后使用 mito_plant | doi:10.1093/nar/gkw955 ; https://github.com/ndierckx/NOVOPlasty | 上文引用的 README 原句 | 全文（PMC5389512）+ README（12,323 字节） |
| 异质性检测见后续论文及两步法 MAF 流程 | doi:10.1093/nargab/lqz011 ; README “Cite” 与 “Heteroplasmy” 节 | 见第 6 章 | 摘要 + README |
| PMAT：基于低覆盖度 HiFi 从头组装植物线粒体；测试 13 种代表性植物；作者评估称仅需 1× HiFi（“only requires 1× HiFi”） | doi:10.1093/hr/uhae023 | 上文引用的摘要原句 | 全文（PMC10925850） |
| PMAT README：支持 HiFi/CLR/ONT；CLR/ONT 须用 Canu 或 NextDenovo；亦可组装叶绿体或动物线粒体；含 `autoMito` 与 `graphBuild` 模式；打开的 README 版本号为 1.5.3 | https://github.com/bichangwei/PMAT | 上文引用的 README 原句 | README（14,309 字节） |
| Oatk：基于 syncmer 的组装器、profile-HMM 与最佳支持路径搜索；涵盖 195 种植物；揭示结构复杂度、异质性与细胞器间 DNA 交换 | doi:10.1186/s13059-025-03676-6 | 上文引用的摘要原句 | 全文（PMC12329965） |
| Oatk README：仅面向 HiFi；示例中 `-c 30` 为拟南芥演示参数；`-c` 宜设为核基因组覆盖度的 5–10× 以过滤核序列和 NUMT | https://github.com/c-zhou/oatk | 上文引用的 README 原句 | README（10,191 字节） |
| HiMT：基于 HiFi 的一键式叶绿体和线粒体组装，自动估计覆盖度、固定 k-mer 前缀、支持笔记本电脑与 GUI；GitHub 面向非商业用户 | doi:10.1016/j.xplc.2025.101467 | 上文引用的摘要原句 | 全文（PMC12447420） |
| `himt assemble -i hifi.fa -o output_dir -t 10`；文档记录 `-d ONT/CLR` 参数 | https://github.com/tang-shuyuan/HiMT | README | README（14,907 字节） |
| PMAT2：适用于植物、动物和真菌线粒体以及植物叶绿体；摘要称约 1× HiFi 即可；参数名与 PMAT 不同 | doi:10.1002/imt2.70064 ; https://github.com/bichangwei/PMAT2 | 摘要与 README | 全文（PMC12371249）+ README |
| MitoHiFi：基于 PacBio HiFi 组装线粒体的 Python 流程；README 第 6 节称 “still not optmized to assemble a plant mitochondria or chloroplast”；`-a plant` 配合 `-c` 用于已有植物细胞器 contig 的收尾；论文说明绿色植物运行应加 `-a plant`、“was optimised to assemble metazoan mitochondrial genomes”、“not optimised to assemble plants or fungal organelles”、植物组装结果因物种而异（“outcomes may vary”），不能直接替代植物图组装器；论文数据集为 368 种后生动物与 6 种真菌 | doi:10.1186/s12859-023-05385-y ; https://github.com/marcelauliano/MitoHiFi | 上文引用的 README 第 6 节及论文原句 | 全文（PMC10354987，2026-11-15 CST 重读）+ README（18,295 字节，重读） |
| Zhou 等（2023，第一作者为 Zhou W 而非 Wang）：ptGAUL 可用 ONT 或 PacBio 长读长在约 50× 质体覆盖度下组装质体基因组 | doi:10.1111/1755-0998.13787 | 上文引用的摘要原句 | 全文（PMC10354735）；ptGAUL README 于 2026-11-27 CST 阅读（github.com/Bean061/ptgaul） |
