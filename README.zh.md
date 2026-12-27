# grapevine-plastid

[English](README.md) | 中文

## 从这里开始

本仓库是植物质体（叶绿体）与线粒体基因组的参考指南，涵盖基因组结构、组装、注释、图谱绘制，以及核内拷贝（NUPT 与 NUMT）、RNA 编辑和异质性。文中说明基本概念，按分析步骤列出工具及其论文或代码仓库，并给出一条参考流程。全篇以葡萄（*Vitis*）作为工作示例。下文各章、目录表与 shell 封装脚本均为参考资料，不作为持续维护的软件包。

| 我想 | 去哪里 |
|---|---|
| 了解核心概念 | [知识地图：概念](docs/KNOWLEDGE_MAP.zh.md#概念) |
| 为特定分析步骤选择工具 | [知识地图：按分析步骤列工具](docs/KNOWLEDGE_MAP.zh.md#按分析步骤列工具) |
| 沿单一路线从读段得到经核查的基因组 | [知识地图：参考流程](docs/KNOWLEDGE_MAP.zh.md#参考流程) |
| 查阅已发表的葡萄细胞器基因组 | [知识地图：葡萄的细胞器基因组](docs/KNOWLEDGE_MAP.zh.md#葡萄的细胞器基因组)；[第 8 章](docs/08_vitis.zh.md) |
| 深入阅读某一专题 | 下面的[目录](#目录) |
| 浏览指南插图 | [`docs/figures/guide/`](docs/figures/guide/README.zh.md) |
| 复用文字、图片或代码 | [`LICENSE`](LICENSE)（代码，MIT）和 [`NOTICE.zh.md`](NOTICE.zh.md)（文字和图，CC BY 4.0） |

<img src="docs/figures/guide/03_organelle_concepts_schematic.png" width="640" alt="四个小图的示意图：带反向重复连接点的四段质体基因组、植物线粒体的重复序列与子环、插入细胞核的细胞器 DNA、RNA 编辑与异质性">

下文各章与目录表组成一份关于**植物叶绿体（质体）与线粒体基因组**的方法笔记，以葡萄（*Vitis*）为核心对象。尽管仓库名写的是 "plastid"，但线粒体从第一页起就在范围之内，涵盖组装、注释、图结构、NUMT/NUPT 转移、RNA 编辑、遗传方式以及细胞器泛基因组与群体数据。这是一份公开教学资料集。其中不含实验室私有组装或未发表结果。

下文及各章文件中的每条事实陈述，原则上均应取自实际打开查阅过的论文或 GitHub 仓库（阅读日期见 `SOURCES_READ.tsv`：2026 年 11 月 15 日和 27 日，CST）。每章末尾均附有**论断与出处表**，依次列出论断内容、DOI 或网址、引用的原句或图表编号，以及阅读范围是摘要还是全文。无法落实出处的表述均予省略，或标注为 [待确认]。阅读日志见 `SOURCES_READ.tsv`。

## 目录

| 章 | 文件（英文 / 中文） | 主要来源 |
|---|---|---|
| 1. 这两种基因组是什么 | [docs/01_overview.md](docs/01_overview.md) / [docs/01_overview.zh.md](docs/01_overview.zh.md) | Jansen 2006（全文）；Gualberto & Newton 2017（摘要）；Sloan 等 2012（全文）；Kozik 等 2019（全文）；Wu 等 2022（摘要）；Christensen 2014（全文）；JIPB 2025 葡萄基因组大小（全文） |
| 2. 组装软件 | [docs/02_assembly.md](docs/02_assembly.md) / [docs/02_assembly.zh.md](docs/02_assembly.zh.md) | GetOrganelle、NOVOPlasty、Freudenthal 比较、PMAT、Oatk、HiMT、PMAT2、MitoHiFi 与长读长质体组装（论文及 GitHub README） |
| 3. 组装图和多种构型 | [docs/03_graphs_conformations.md](docs/03_graphs_conformations.md) / [docs/03_graphs_conformations.zh.md](docs/03_graphs_conformations.zh.md) | GetOrganelle；Kozik 2019；Fischer 等 2022；GSAT（仅摘要）；Oatk；Bandage；JIPB 图 S1 |
| 4. 注释和作图 | [docs/04_annotation_visualization.md](docs/04_annotation_visualization.md) / [docs/04_annotation_visualization.zh.md](docs/04_annotation_visualization.zh.md) | GeSeq、CPGAVAS2、PGA、OGDRAW、Chloroplot、IRscope（摘要）、ODNA |
| 5. NUMT 和 NUPT | [docs/05_numt_nupt.md](docs/05_numt_nupt.md) / [docs/05_numt_nupt.zh.md](docs/05_numt_nupt.zh.md) | 2026 年 NUPT 综述；JIPB 2025；Oatk 的 DNA 交换结果 |
| 6. 异质性和 RNA 编辑 | [docs/06_heteroplasmy_rna_editing.md](docs/06_heteroplasmy_rna_editing.md) / [docs/06_heteroplasmy_rna_editing.zh.md](docs/06_heteroplasmy_rna_editing.zh.md) | NOVOPlasty；PREP-Mt；PREPACT 1（摘要）、2.0 与 3.0（全文）；Gualberto & Newton 2017；Oatk |
| 7. 遗传与核质互作 | [docs/07_inheritance_cytonuclear.md](docs/07_inheritance_cytonuclear.md) / [docs/07_inheritance_cytonuclear.zh.md](docs/07_inheritance_cytonuclear.zh.md) | Birky 2001（摘要）；JXB 2026 综述（全文）；JIPB 2025 |
| 8. 葡萄上的细胞器研究 | [docs/08_vitis.md](docs/08_vitis.md) / [docs/08_vitis.zh.md](docs/08_vitis.zh.md) | Jansen 2006；Arroyo-García 等 2006（摘要）；Zecca 等 2012（摘要）；Tabidze 等 2014（摘要）；PLOS ONE 2018；JIPB 2025；IJMS 2026（409 份品种） |
| 9. 细胞器泛基因组和群体数据 | [docs/09_pangenome_popgen.md](docs/09_pangenome_popgen.md) / [docs/09_pangenome_popgen.zh.md](docs/09_pangenome_popgen.zh.md) | JIPB 的 Grapepan_mt / Grapepan_cp；IJMS 2026；Arroyo-García 2006；Tabidze 2014 |

[figures/](figures/) 目录下的插图均为原创 SVG 绘图，不转载期刊原图，由脚本 [scripts/figures/draw_organelle_schematics.py](scripts/figures/draw_organelle_schematics.py) 生成。

## 包装脚本

[scripts/wrappers/](scripts/wrappers/) 中的 shell 封装脚本仅打印取自工具 README 或论文的命令行，支持 `--dry-run` 与 `--help` 选项。**这些脚本未在本机上用真实测序读段运行过。** GetOrganelle、PMAT、Oatk、NOVOPlasty 和 HiMT 等二进制程序均未在此执行。

## 明确不当成定论的地方

- JIPB 2025 正文称，在 33 份葡萄（*Vitis*）种质的质体基因组中，“TEs accounted for about 87% (Tables S4, S5)”。这一表述确见于原文。PMC XML 中缺少附表，但 Europe PMC 的补充文件保留了附表（2026 年 11 月 27 日查阅，CST）：按 33 个质体基因组求均值，表 S5 仅计散在重复（total interspersed repeats）约为 84%（单基因组 0.839–0.845），纳入全部重复类别（包括 small RNA、卫星序列、简单重复与低复杂度区域）则约为 88%（单基因组 0.883–0.887）。正文给出约 87%，未说明采用哪一统计口径。即便如此，在长 159–164 kb、具四分结构的质体基因组中出现 87% 的 TE 含量，仍难以与 Jansen 等 2006 年描述的典型未重排葡萄（*Vitis*）质体基因组相契合。应仅将 87% 视为该文的重复序列注释结果，不要当作质体基因组的普遍属性。
- 此处不提供用于 LTR 或细胞器定年的葡萄特异性替代速率。
- 本目录不包含任何私有葡萄线粒体项目文件的副本。

## 目录表

[catalog/CATALOG.tsv](catalog/CATALOG.tsv) 仅收录各章实际阅读并引用的文献来源。`SOURCES_READ.tsv` 则是涵盖更广的查阅日志，记录了所有打开过的条目，包括按标题检索命中但**未**纳入教学正文的离题文献。

## 本仓库不包含

- 不涵盖核基因组存在/缺失变异（PAV）或图结构工作：见 [vitis-pangenome](https://github.com/Xuzhen-Li/vitis-pangenome)
- 不涵盖理论档案或经典文献文件夹：见 [genomics-theory-mining](https://github.com/Xuzhen-Li/genomics-theory-mining)
- 不涵盖古 DNA 损伤或鉴定：见 [grapevine-adna](https://github.com/Xuzhen-Li/grapevine-adna)
- 不涵盖现代 167K 产物：见 [grapeancestry](https://github.com/Xuzhen-Li/grapeancestry)

## 后续计划更新

后续补充仅限于方法、脚本与笔记：

- 质体组装笔记
- 质体泛基因组与系统发育分析流程
- 数据公开发布后的公开数据集指引

后续不会纳入未发表的基因型数据、私有坐标或样本级矩阵。

## 参见

- [vitis-pangenome](https://github.com/Xuzhen-Li/vitis-pangenome) - 核图泛基因组、PAV 与混合变异/剂量
- [grapevine-adna](https://github.com/Xuzhen-Li/grapevine-adna) - 损伤、鉴定与古 DNA 捕获
- [genomics-theory-mining](https://github.com/Xuzhen-Li/genomics-theory-mining) - 每篇经典文献对应一个独立文件夹

**作者：** Xuzhen Li - [ORCID](https://orcid.org/0000-0003-3670-6657)
