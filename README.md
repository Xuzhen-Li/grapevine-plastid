# grapevine-plastid

English | [中文](README.zh.md)

## Start here

This repository is a reference guide to plant plastid (chloroplast) and mitochondrial genomes, covering their architecture, assembly, annotation, and map drawing alongside nuclear copies (NUPT and NUMT), RNA editing, and heteroplasmy. It explains the underlying concepts, lists tools for each analytical step with their papers or repositories, and lays out one reference workflow. Grapevine (*Vitis*) serves as the worked example throughout. The chapters, catalogue, and shell wrappers below are reference material, not a maintained software package.

| I want to | Go to |
|---|---|
| learn the core concepts | [Knowledge map: concepts](docs/KNOWLEDGE_MAP.md#concepts) |
| choose a tool for a specific step | [Knowledge map: tools by analysis step](docs/KNOWLEDGE_MAP.md#tools-by-analysis-step) |
| follow one route from reads to a checked genome | [Knowledge map: reference workflow](docs/KNOWLEDGE_MAP.md#reference-workflow) |
| review the published grapevine organelle genomes | [Knowledge map: grapevine organelle genomes](docs/KNOWLEDGE_MAP.md#grapevine-organelle-genomes); [chapter 8](docs/08_vitis.md) |
| read one topic in depth | [Contents](#contents) below |
| browse the guide figures | [`docs/figures/guide/`](docs/figures/guide/README.md) |
| reuse text, figures, or code | [`LICENSE`](LICENSE) (code, MIT) and [`NOTICE.md`](NOTICE.md) (text and figures, CC BY 4.0) |

<img src="docs/figures/guide/03_organelle_concepts_schematic.png" width="640" alt="Schematic with four panels: the four-part plastome with inverted-repeat junctions, plant mitochondrial repeats and sub-circles, organelle DNA inserted in the nucleus, and RNA editing with heteroplasmy">

The chapters and catalogue below form a methods notebook on **plant chloroplast (plastid) and mitochondrial genomes**, centered on grapevine (*Vitis*). Although the repository name says "plastid", mitochondria are in scope from the first page: assembly, annotation, graph structure, NUMT/NUPT traffic, RNA editing, inheritance, and organelle pangenomes and population data. This is a public teaching collection and contains no private lab assemblies or unpublished results.

Every factual statement below and in the chapter files is meant to come from a paper or GitHub repository that was directly opened (reading dates are recorded in `SOURCES_READ.tsv`: 15 and 27 November 2026, CST). Each chapter closes with a **claim–source table** giving the claim, the DOI or URL, a quoted sentence or figure/table label, and whether the abstract or full text was read. Claims that could not be sourced are omitted or marked [待确认]. The reading log is `SOURCES_READ.tsv`.

## Contents

| Chapter | File (English / Chinese) | Built from |
|---|---|---|
| 1. What these genomes are | [docs/01_overview.md](docs/01_overview.md) / [docs/01_overview.zh.md](docs/01_overview.zh.md) | Jansen 2006 (full text); Gualberto & Newton 2017 (abstract); Sloan et al. 2012 (full text); Kozik et al. 2019 (full text); Wu et al. 2022 (abstract); Christensen 2014 (full text); JIPB 2025 grape sizes (full text) |
| 2. Assembly tools | [docs/02_assembly.md](docs/02_assembly.md) / [docs/02_assembly.zh.md](docs/02_assembly.zh.md) | GetOrganelle, NOVOPlasty, Freudenthal comparison, PMAT, Oatk, HiMT, PMAT2, MitoHiFi, and long-read plastid assembly (papers and GitHub READMEs) |
| 3. Graphs and alternative conformations | [docs/03_graphs_conformations.md](docs/03_graphs_conformations.md) / [docs/03_graphs_conformations.zh.md](docs/03_graphs_conformations.zh.md) | GetOrganelle; Kozik 2019; Fischer et al. 2022; GSAT (abstract only); Oatk; Bandage; JIPB Fig. S1 |
| 4. Annotation and maps | [docs/04_annotation_visualization.md](docs/04_annotation_visualization.md) / [docs/04_annotation_visualization.zh.md](docs/04_annotation_visualization.zh.md) | GeSeq, CPGAVAS2, PGA, OGDRAW, Chloroplot, IRscope (abstract), ODNA |
| 5. NUMTs and NUPTs | [docs/05_numt_nupt.md](docs/05_numt_nupt.md) / [docs/05_numt_nupt.zh.md](docs/05_numt_nupt.zh.md) | NUPT review 2026; JIPB 2025; Oatk DNA-exchange result |
| 6. Heteroplasmy and RNA editing | [docs/06_heteroplasmy_rna_editing.md](docs/06_heteroplasmy_rna_editing.md) / [docs/06_heteroplasmy_rna_editing.zh.md](docs/06_heteroplasmy_rna_editing.zh.md) | NOVOPlasty; PREP-Mt; PREPACT 1 (abstract), 2.0 and 3.0 (full text); Gualberto & Newton 2017; Oatk |
| 7. Inheritance and cytonuclear interaction | [docs/07_inheritance_cytonuclear.md](docs/07_inheritance_cytonuclear.md) / [docs/07_inheritance_cytonuclear.zh.md](docs/07_inheritance_cytonuclear.zh.md) | Birky 2001 (abstract); JXB 2026 review (full text); JIPB 2025 |
| 8. Grapevine organelle work | [docs/08_vitis.md](docs/08_vitis.md) / [docs/08_vitis.zh.md](docs/08_vitis.zh.md) | Jansen 2006; Arroyo-García et al. 2006 (abstract); Zecca et al. 2012 (abstract); Tabidze et al. 2014 (abstract); PLOS ONE 2018; JIPB 2025; IJMS 2026 (409 cultivars) |
| 9. Organelle pangenomes and population data | [docs/09_pangenome_popgen.md](docs/09_pangenome_popgen.md) / [docs/09_pangenome_popgen.zh.md](docs/09_pangenome_popgen.zh.md) | JIPB Grapepan_mt / Grapepan_cp; IJMS 2026; Arroyo-García 2006; Tabidze 2014 |

All figures in [figures/](figures/) are original SVG drawings rather than journal reprints, generated by [scripts/figures/draw_organelle_schematics.py](scripts/figures/draw_organelle_schematics.py).

## Software wrappers

The shell wrappers in [scripts/wrappers/](scripts/wrappers/) print command lines taken from tool READMEs or papers and support `--dry-run` and `--help`. **They have not been run against real reads on this machine.** Binaries such as GetOrganelle, PMAT, Oatk, NOVOPlasty, and HiMT were not executed here.

## What we are not claiming

- The JIPB 2025 main text reports that in the plastid genomes of 33 *Vitis* accessions, “TEs accounted for about 87% (Tables S4, S5)”. That sentence is in the published article. Although the supplementary tables are missing from the PMC XML, they are included in the Europe PMC supplementary file (read 27 November 2026, CST): averaged across the 33 plastomes, Table S5 gives about 84% for interspersed repeats alone (0.839–0.845 per plastome) and about 88% when all repeat classes are tallied (small RNA, satellites, simple repeats, and low-complexity regions; 0.883–0.887 per plastome). The main text cites about 87% without stating which measure it used. Even so, 87% TE content in a 159–164 kb, four-part plastome is hard to reconcile with the typical unrearranged *Vitis* plastome described by Jansen et al. 2006. Treat the 87% figure as that paper’s repeat-annotation result rather than a general property of plastids.
- No grape-specific substitution rate is provided here for LTR or organelle dating.
- This folder does not include copies of any private grape-mitochondria project files.

## Catalogue

[catalog/CATALOG.tsv](catalog/CATALOG.tsv) indexes only the sources read and cited in a chapter. `SOURCES_READ.tsv` is the broader log of everything opened, including off-topic hits returned by title searches that were **not** used in the teaching text.

## This is not

* Not nuclear PAV or graph work: see [vitis-pangenome](https://github.com/Xuzhen-Li/vitis-pangenome)
* Not theory dossiers or classic-paper folders: see [genomics-theory-mining](https://github.com/Xuzhen-Li/genomics-theory-mining)
* Not aDNA damage or authentication: see [grapevine-adna](https://github.com/Xuzhen-Li/grapevine-adna)
* Not the modern 167K product: see [grapeancestry](https://github.com/Xuzhen-Li/grapeancestry)

## What will land later

Future additions are limited to methods, scripts, and notes:

- Plastid assembly notes
- Plastid pangenome and phylogeny recipes
- Pointers to public datasets once a release exists

No unpublished genotypes, private coordinates, or sample-level matrices will be included.

## See also

- [vitis-pangenome](https://github.com/Xuzhen-Li/vitis-pangenome) - nuclear graphs, PAV, and mixed-variant / dosage
- [grapevine-adna](https://github.com/Xuzhen-Li/grapevine-adna) - damage, authentication, and aDNA capture
- [genomics-theory-mining](https://github.com/Xuzhen-Li/genomics-theory-mining) - one classic paper per folder

**Author:** Xuzhen Li - [ORCID](https://orcid.org/0000-0003-3670-6657)
