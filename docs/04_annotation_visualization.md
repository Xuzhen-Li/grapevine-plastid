# 4. Annotation and map-drawing tools

## Annotators

**GeSeq** (Tillich et al. 2017, full text, doi:10.1093/nar/gkx391) is a web-based annotator for organelle genomes whose title cites “versatile and accurate annotation of organelle genomes.” Any statement regarding its scope or accuracy should rest on the paper’s abstract and results rather than undocumented flags. For plastomes specifically, **CPGAVAS2** (Shi et al. 2019, full text, doi:10.1093/nar/gkz345) is characterized in its title as “an integrated plastome sequence annotator and analyzer.”

For command-line batch processing, **PGA, Plastid Genome Annotator** (Qu, Moore, Li and Yi 2019, full text, doi:10.1186/s13007-019-0435-7) handles many plastomes in one run. Its abstract outlines the search strategy and output files:

> “In contrast to current existing tools, PGA uses reference plastomes as the query and unannotated target plastomes as the subject to locate genes, which we refer to as the reverse query-subject BLAST search approach. PGA accurately identifies gene and intron boundaries as well as intron loss. The program outputs GenBank-formatted files as well as a log file to assist users in verifying annotations.”

Both the paper and the consulted repository README list the project page at https://github.com/quxiaojian/PGA.

**ODNA** (2023, full text, doi:10.1093/bioinformatics/btad326), published under the title “ODNA: identification of organellar DNA by machine learning,” serves a different role: it is a classifier for organellar DNA rather than a gene annotator.

## Map drawing and IR junctions

Two releases of **OGDRAW** were examined in full text. Lohse, Drechsel, Kahlau and Bock (2013, full text, doi:10.1093/nar/gkt289) described OrganellarGenomeDRAW as “a suite of tools for generating physical maps of plastid and mitochondrial genomes.” Greiner, Lehwark and Bock (2019, full text, doi:10.1093/nar/gkz238) later presented version 1.3.1 as “the standard tool to draw graphical maps of plastid and mitochondrial genomes,” combining a new front end, a local copy of the NCBI RefSeq organelle database, and processing of many (multi-)GenBank files in one run. The abstract states: “The new OGDRAW server can be accessed at https://chlorobox.mpimp-golm.mpg.de/OGDraw.html.”

**Chloroplot** (Zheng et al. 2020, full text, doi:10.3389/fgene.2020.576124) offers another online plotting option, presented in its title as “An Online Program for the Versatile Plotting of Organelle Genomes.” For chloroplast junction sites, **IRscope** (Amiryousefi, Hyvönen and Poczai 2018, abstract only, doi:10.1093/bioinformatics/bty220) is introduced as “an online program to visualize the junction sites of chloroplast genomes.” Coverage of IRscope rests on the abstract alone, as the full text was not obtained.

![Circular maps of the complete chloroplast genomes of Vitis flexuosa (A) and V. amurensis (B), with genes colour-coded by function.](../figures/verified_20261224/vitisplastome2024_fig2_chloroplast_maps.png)

*Circular maps of the complete chloroplast genomes of Vitis flexuosa (A) and V. amurensis (B), with genes colour-coded by function.* Kim JH, Kim K, Kim Y et al. (2024). Chloroplast Genomes of Vitis flexuosa and Vitis amurensis: Molecular Structure, Phylogenetic, and Comparative Analyses for Wild Plant Conservation. *Genes* 15, Fig. 2. [doi:10.3390/genes15060761](https://doi.org/10.3390/genes15060761). Licence: CC BY 4.0; the figure cropped from the rendered article page, content unchanged.

![Comparison of the boundaries between the LSC, IRb, SSC and IRa regions in chloroplast genomes of V. vinifera varieties.](../figures/verified_20261224/G07_M085_vitis_plastome_IR_boundary_comparison_PMC11432254_fig2.jpg)

*Comparison of the boundaries between the LSC, IRb, SSC and IRa regions in chloroplast genomes of V. vinifera varieties.* Sharko F, Petrova K, Patrushev M et al. (2024). *International Journal of Molecular Sciences* 25, Fig. 2. [doi:10.3390/ijms25189928](https://doi.org/10.3390/ijms25189928) (PMC11432254). Licence: CC BY 4.0; reproduced unchanged.

![Comparison of inverted-repeat boundaries in the chloroplast genomes of Vitis species.](../figures/verified_20261224/G08_M085_vitis_species_plastome_IR_boundaries_PMC11203327_fig6.jpg)

*Comparison of inverted-repeat boundaries in the chloroplast genomes of Vitis species.* Kim JH, Kim K, Kim Y et al. (2024). *Genes* 15, Fig. 6. [doi:10.3390/genes15060761](https://doi.org/10.3390/genes15060761) (PMC11203327). Licence: CC BY 4.0; reproduced unchanged.

## Claim–source table

| Claim | Source | Quoted sentence or figure/table | What was read |
|---|---|---|---|
| GeSeq annotates organelle genomes | doi:10.1093/nar/gkx391 | Paper title | Full text (PMC5570176) |
| CPGAVAS2 is an integrated plastome annotator and analyzer | doi:10.1093/nar/gkz345 | Paper title | Full text (PMC6602467) |
| PGA: reverse query-subject BLAST; annotation of many plastomes in one run; GenBank + log; GitHub quxiaojian/PGA | doi:10.1186/s13007-019-0435-7 ; https://github.com/quxiaojian/PGA | Abstract sentences quoted above | Full text (PMC6528300) + README |
| ODNA identifies organellar DNA by machine learning | doi:10.1093/bioinformatics/btad326 | Paper title | Full text (PMC10229373) |
| OGDRAW 2013: physical maps of plastid and mitochondrial genomes | doi:10.1093/nar/gkt289 | Paper title | Full text (PMC3692101) |
| OGDRAW 1.3.1 is presented as the standard map-drawing tool; RefSeq copy; multi-GenBank input; server URL | doi:10.1093/nar/gkz238 | Abstract sentences quoted above | Full text (PMC6602502) |
| Chloroplot: online plotting of organelle genomes | doi:10.3389/fgene.2020.576124 | Paper title | Full text (PMC7545089) |
| IRscope visualizes chloroplast IR junction sites | doi:10.1093/bioinformatics/bty220 | Paper title | Abstract only |
