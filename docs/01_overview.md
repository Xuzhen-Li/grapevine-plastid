# 1. What plastid and plant mitochondrial genomes are

Every statement in this chapter comes directly from the papers listed in the table at the end.

## Plastid genomes, with a *Vitis* example

Jansen et al. (2006) reported the complete chloroplast genome of *Vitis vinifera*, stating in the results section of the full text:

> “The complete chloroplast genome of grape is 160,928 bp in length (Fig. 1) and includes a pair of inverted repeats 26,358 bp long, separated by a small and a large single copy region of 19,065 bp and 89,147 bp, respectively. The grape chloroplast genome has 113 unique genes, 18 of which are duplicated in the IR, for a total of 131 genes (Fig. 1).”

They also noted that its gene content and order “is identical to many other unrearranged angiosperm chloroplast genomes, including tobacco.” Figure F1 in this repository redraws that four-part layout from these numbers rather than reprinting their Fig. 1.

In a later grape study, Hou et al. (JIPB 2025, full text) assembled plastid genomes from 33 wild and domesticated *Vitis* accessions:

> “For plastid genome assembly, all 33 grape genomes were successfully assembled into the typical four-part ring structure, ranging in size from 159,011 bp (*Vitis vinifera* ssp. *sylvestris*: Vs) to 163,619 bp (*Vitis vinifera* cv. Cabernet Franc: Vcf). The average GC content of the plastid genomes was 37.38%.”

Both the size range and the four-part organization agree in outline with Jansen et al. The same JIPB sentence continues with “while TEs accounted for about 87% (Tables S4, S5).” Tables S4 and S5 are absent from the PMC full-text XML, but both appear in the Europe PMC supplementary file (read 27 November 2026, CST). Averaged across the 33 plastomes, Table S5 reports about 84% for interspersed repeats alone (0.839–0.845 per plastome) and about 88% across all repeat classes combined (adding small RNA, satellites, simple repeats, and low-complexity regions; 0.883–0.887), whereas the main text states about 87% and the paper does not specify which measure it used. Table S4 likewise lists plastomes of 159,011–161,067 bp, so the 163,619 bp upper bound appears only in the main text. Because 87% is difficult to square with a compact plastome, that figure is **not taught as plastid composition** and is retained only in the claim table; it should not be read as contradicting Jansen et al.’s compact 160,928 bp plastome.

## Plant mitochondrial genomes are larger and more structurally fluid

Gualberto and Newton (2017, abstract only) summarized the structural dynamics of angiosperm mitochondrial genomes:

> “The large mitochondrial genomes of angiosperms are unusually dynamic because of recombination activities involving repeated sequences. These activities generate subgenomic forms and extensive genomic variation even within the same species. Such changes in genome structure are responsible for the rapid evolution of plant mitochondrial DNA and for the variants associated with cytoplasmic male sterility and abnormal growth phenotypes.”

Wu, Liao, Zhang, Tembrock, and Broz (2022, Crossref abstract only; first authors Wu et al., not “Wu, Liao, and Liu”) reported the size span across published assemblies:

> “The sizes of fully sequenced plant mitochondrial genomes span over a 100-fold range from 66 kb in *Viscum scurruloideum* to 11 000 kb in *Silene conica*. In addition to the typical circular structure, some species of plants also possess linear, and even multichromosomal, architectures.”

That upper extreme comes from the *Silene* study by Sloan et al. (2012, full text), titled “Rapid evolution of enormous, multichromosomal genomes in flowering plant mitochondria with exceptionally high mutation rates.” Rely on the abstract (from the PMC full text) rather than paraphrasing mutation-rate values not copied into this chapter; when a numeric rate is needed, open that paper’s results and quote it instead of inventing one for grape.

Christensen (2014, full text) discussed why plant mitochondrial mutation and “junk” DNA must be considered alongside repair. No unreplicated numbers are pulled from that paper here; it is listed because the full text was read as background for why assembly graphs matter.

## “One ring” is not a safe default for plant mitochondria

In *PLOS Genetics*, Kozik et al. (2019, full text) titled their paper “The alternative reality of plant mitochondrial DNA: One ring does not rule them all.” The study assembles and compares mitochondrial genomes of domesticated (*Lactuca sativa*) and wild (*L. saligna* and *L. serriola*) lettuce, not *Arabidopsis*, interpreting them as a graph of alternative structures rather than a single master circle. Chapter 3 returns to this point with assembly tools.

![Recombination across repeats turns the major isoform of a plant mitochondrial genome into minor isoforms.](../figures/verified_20261224/S11_mito2019_fig5_isoform_recombination_schematic.png)

*Recombination across repeats turns the major isoform of a plant mitochondrial genome into minor isoforms.* Kozik A et al. (2019). The alternative reality of plant mitochondrial DNA: one ring does not rule them all. *PLOS Genetics* 15, Fig. 5 (schematic part). [doi:10.1371/journal.pgen.1008373](https://doi.org/10.1371/journal.pgen.1008373) (PMC6742443). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

For grape, Hou et al. (JIPB 2025, full text) reported mitochondrial assemblies across the same 33 accessions:

> “The assembled mitochondrial genomes ranged in size from 663.16 kb (*Vitis rotundifolia*: Vmu) to 817.37 kb (*Vitis vinifera* cv. Carmenere: Vca) and contained 108–129 genes. … The GC content of the mitochondrial genomes has remained relatively consistent, with an average of approximately 44%. The proportion of TEs in the mitochondrial genome is about 22% (Tables S2, S3).”

As with the plastomes, the 22% TE figure rests on the supplementary tables. Averaged across the 33 mitogenomes, Table S3 (Europe PMC supplementary file, read 27 November 2026, CST) reports 0.215 for interspersed repeats alone (0.204–0.240 per mitogenome) and 0.223 across all repeat classes combined (adding small RNA, satellites, simple repeats, and low-complexity regions; 0.212–0.250). “About 22%” therefore matches the all-classes mean, whereas interspersed repeats alone average about 21.5%, and the paper does not specify which measure it used. The size and gene-count ranges appear in the main text.

## Claim–source table

| Claim | Source | Quoted sentence or figure/table | What was read |
|---|---|---|---|
| *V. vinifera* chloroplast genome is 160,928 bp, with IR 26,358 bp, SSC 19,065 bp, LSC 89,147 bp, and 113 unique genes (18 duplicated in the IR; 131 total) | doi:10.1186/1471-2148-6-32 | “The complete chloroplast genome of grape is 160,928 bp in length … 113 unique genes, 18 of which are duplicated in the IR, for a total of 131 genes (Fig. 1).” | Full text (PMC1479384) |
| Grape plastome gene order matches unrearranged angiosperms, including tobacco | doi:10.1186/1471-2148-6-32 | “The gene content and order of *Vitis* is identical to many other unrearranged angiosperm chloroplast genomes, including tobacco.” (abstract / opening results) | Full text |
| 33 *Vitis* plastomes assembled as four-part rings, 159,011–163,619 bp; mean GC 37.38% | doi:10.1111/jipb.13968 | Sentence quoted in the chapter, citing Tables S4, S5 | Full text (PMC12498075); Table S4 (read 2026-11-27 CST) lists 159,011–161,067 bp, so 163,619 bp is a main-text value only |
| “TEs accounted for about 87%” of those plastid genomes | doi:10.1111/jipb.13968 | Same sentence, Tables S4, S5 | Full text; Table S5 (read 2026-11-27 CST): about 84% for interspersed repeats only (0.839–0.845 per plastome), about 88% across all repeat classes (0.883–0.887); text states about 87% without specifying the measure; not taught as plastid composition |
| Angiosperm mitogenomes are dynamic because of repeat-mediated recombination, yielding subgenomes and CMS-associated variants | doi:10.1146/annurev-arplant-043015-112232 | Abstract sentences quoted above | Abstract only |
| Published plant mitogenomes span 66 kb (*V. scurruloideum*) to 11,000 kb (*S. conica*); linear and multichromosomal forms exist | doi:10.1111/jse.12655 | Abstract sentences quoted above | Abstract only |
| Enormous, multichromosomal *Silene* mitogenomes with high mutation rates | doi:10.1371/journal.pbio.1001241 | Paper title; abstract in PMC full text | Full text (PMC3260318) |
| Plant mtDNA should not be assumed to be a single master circle | doi:10.1371/journal.pgen.1008373 | Paper title “One ring does not rule them all” | Full text (PMC6742443) |
| 33 *Vitis* mitogenomes: 663.16–817.37 kb, 108–129 genes; mean GC ~44%; TE proportion “about 22%” (S2, S3) | doi:10.1111/jipb.13968 | Sentence quoted in the chapter | Full text; Table S3 (read 2026-11-27 CST): mean 0.215 for interspersed repeats only, 0.223 with all repeat classes; “about 22%” matches the all-classes mean; measure is not stated |
