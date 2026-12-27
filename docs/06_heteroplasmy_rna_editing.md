# 6. Heteroplasmy and RNA editing

## What “heteroplasmy” refers to in the papers we opened

No general textbook definition of heteroplasmy was drawn from the 2017 NOVOPlasty assembly paper or the Oatk 2025 abstract. Instead, the discussion below uses the operational sense from the 2019 NOVOPlasty paper (Dierckxsens, Mardulyn and Smits; recorded as 2020 by EuropePMC and cited as 2019 in the README; doi:10.1093/nargab/lqz011), which describes a method that “detects intra-individual polymorphisms within mitochondrial and chloroplast genomes … and looks for linkage among polymorphic sites.” A broader biological definition remains **[待确认]** until a defining sentence is quoted from a paper opened for that purpose.

The NOVOPlasty GitHub README (https://github.com/ndierckx/NOVOPlasty) describes the program as “The organelle assembler and heteroplasmy caller.” Its “Cite” section advises users: “If you use the heteroplasmy or variance calling option, please cite both articles,” pairing the 2017 assembly paper (doi:10.1093/nar/gkw955) with the 2019/2020 heteroplasmy paper (doi:10.1093/nargab/lqz011). Because the 2017 article covers assembly alone, it is not the citation for the heteroplasmy caller.

The “Heteroplasmy” section of the README specifies a sequential workflow using MAF. Users first assemble the genome with MAF left unset, then provide the resulting sequence as both reference and seed with MAF set in the range 0.007–0.49 (“0.01 will detect heteroplasmy of >1%”). Whether a MAF of 0.01 is actually detected depends on sequencing depth, which is an inference of this repository rather than a statement in the README.

Across a broader sample of plants, Oatk (Zhou et al. 2025, full text) lists heteroplasmy among the “insights” from assemblies of 195 plant species. Gualberto and Newton (2017, abstract) link the loss of nuclear repair functions to “increased ectopic recombination, genome instability, and heteroplasmy.”

As recorded in Chapter 5, the GSAT abstract (He et al. 2023, not Wang) found that NUMTs in thale cress “strongly affected the frequency evaluation of the homologous structures in the mitogenome.” Whether a low-frequency SNP called as heteroplasmy in short-read data can also arise from a NUMT or NUPT is **[待确认]**, since GSAT addressed structure-frequency estimates rather than low-frequency SNP calls.

We did not consult a grape-specific heteroplasmy-frequency table, leaving any heteroplasmy rate for grape **[待确认]** until a paper is read specifically for that figure.

![Heteroplasmy segregates as cells divide, until daughter cells become homoplasmic.](../figures/verified_20261224/S10_inheritance2025_fig3_heteroplasmy_segregation.png)

*Heteroplasmy segregates as cells divide, until daughter cells become homoplasmic.* Chung KP (2025). *Plant Physiology*, Fig. 3. [doi:10.1093/plphys/kiaf168](https://doi.org/10.1093/plphys/kiaf168) (PMC12079397). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

## Predicting C-to-U (and, in some plant clades, U-to-C) RNA editing

The PREPACT 3.0 paper (Lenz, Hein and Knoop 2018, full text, doi:10.1186/s12859-018-2244-9) states:

> “Gene expression in plant chloroplasts and mitochondria is affected by RNA editing. Numerous C-to-U conversions, accompanied by reverse U-to-C exchanges in some plant clades, alter the genetic information encoded in the organelle genomes.”

PREPACT 2.0 (Lenz and Knoop 2013, full text) similarly refers to “up to thousands of targeted C-to-U and U-to-C substitutions in mitochondria and chloroplasts of certain plants.” Reverse U-to-C editing should therefore not be assumed for every plant lineage. In grape, Picardi et al. (2010, full text, doi:10.1093/nar/gkq202) report 44 additional editing modifications in mitochondrial tRNAs and group II introns (“38 C-to-U and 6 U-to-C”). They also observe that some non-canonical calls from Solexa/Illumina reads lacked support from SOLiD reads, whereas another U-to-C change next to an anticodon was supported by SOLiD data. Whether U-to-C editing occurs in *Vitis* plastids was not established in any paper we read and is still **[待确认]**.

**PREP-Mt** (Mower 2005, full text, doi:10.1186/1471-2105-6-96) is published under the title “PREP-Mt: predictive RNA editor for plant mitochondrial genes.” Its abstract focuses on identifying “C to U RNA editing sites in plant mitochondrial protein-coding genes.”

These tools predict or catalogue editing sites from organelle sequences, though we did not run them here. The PREP-Mt abstract notes that prediction “could reduce or even eliminate the need for experimental determination of editing sites for many sequences.” Even so, for a new *Vitis* accession we still treat transcriptome validation as the check that a predicted site is actually edited, and we mark any claim that prediction can replace that check in grape as **[待确认]**.

![Pentatricopeptide repeat (PPR) proteins and C-to-U RNA editing in plant organelles.](../figures/verified_20261224/G11_M089_ppr_organelle_rna_editing_PMC13326993_fig1.jpg)

*Pentatricopeptide repeat (PPR) proteins and C-to-U RNA editing in plant organelles.* Wu M, Cai M, Zhai R et al. (2026). *Journal of Integrative Plant Biology*, Fig. 1. [doi:10.1111/jipb.70217](https://doi.org/10.1111/jipb.70217) (PMC13326993). Licence: CC BY 4.0; reproduced unchanged.

## Claim–source table

| Claim | Source | Quoted sentence or figure/table | What was read |
|---|---|---|---|
| NOVOPlasty README: organelle assembler and heteroplasmy caller; cite both the 2017 assembly paper and the 2019/2020 heteroplasmy paper if the caller is used | https://github.com/ndierckx/NOVOPlasty ; doi:10.1093/nar/gkw955 ; doi:10.1093/nargab/lqz011 | README “Cite” section, quoted above | README (12,323 bytes) + 2017 full text + 2019/2020 abstract (PMC7671380) |
| 2019/2020 paper: detects intra-individual polymorphisms in mt and cp genomes and looks for linkage among polymorphic sites | doi:10.1093/nargab/lqz011 | Abstract phrase quoted above | Abstract (EuropePMC year 2020; README cites 2019) |
| Official heteroplasmy run: assemble first without MAF; then use the assembly as reference and seed and set MAF 0.007–0.49 (“0.01 will detect heteroplasmy of >1%”); whether 0.01 is detected depends on depth (repository inference) | https://github.com/ndierckx/NOVOPlasty | README “Heteroplasmy” / MAF explanation | README |
| Oatk paper discusses heteroplasmy among results from 195 species | doi:10.1186/s13059-025-03676-6 | Abstract | Full text |
| Loss of certain nuclear repair activities increases ectopic recombination, instability and heteroplasmy | doi:10.1146/annurev-arplant-043015-112232 | Abstract | Abstract only |
| RNA editing: numerous C-to-U conversions, with reverse U-to-C in some plant clades | doi:10.1186/s12859-018-2244-9 | Sentence quoted above | Full text (PMC6029061) |
| PREP-Mt predicts C-to-U sites in plant mitochondrial protein-coding genes | doi:10.1186/1471-2105-6-96 | Title / abstract | Full text (PMC1087475) |
| U-to-C editing in *Vitis* mitochondria | doi:10.1093/nar/gkq202 | “38 C-to-U and 6 U-to-C” among 44 additional modifications in tRNAs and group II introns | Full text (PMC2919710), read 2026-11-27 CST; in *Vitis* plastids **[待确认]** |
| Low-frequency short-read “heteroplasmy” SNPs versus NUMT/NUPT | — | — | Not established by GSAT’s structure-frequency result; **[待确认]** |
| Numeric grape heteroplasmy rates | — | — | Not read; **[待确认]** |
