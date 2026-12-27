# 3. Assembly graphs and alternative conformations

Plant mitochondrial DNA is often represented more faithfully as an assembly graph than as a single circle. This chapter brings together documented statements from the primary papers and tool READMEs that were opened directly.

## Why a graph

The case against forcing plant mitochondrial genomes into a single circular map was stated directly in the title of Kozik et al. (2019, full text), “The alternative reality of plant mitochondrial DNA: One ring does not rule them all.” Their study argues explicitly against treating one master circle as the default description of plant mtDNA.

![Recombination across repeats turns the major isoform of a plant mitochondrial genome into minor isoforms.](../figures/verified_20261224/S11_mito2019_fig5_isoform_recombination_schematic.png)

*Recombination across repeats turns the major isoform of a plant mitochondrial genome into minor isoforms.* Kozik A et al. (2019). The alternative reality of plant mitochondrial DNA: one ring does not rule them all. *PLOS Genetics* 15, Fig. 5 (schematic part). [doi:10.1371/journal.pgen.1008373](https://doi.org/10.1371/journal.pgen.1008373) (PMC6742443). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

Gualberto and Newton (2017, abstract) had already framed the biology behind this organization, noting that recombination at repeats “generate[s] subgenomic forms and extensive genomic variation even within the same species.” Fischer et al. (2022, full text, doi:10.1093/nargab/lqac027) provide a worked example of encoding that complexity as a graph in “Graph-based models of the *Oenothera* mitochondrial genome capture the enormous complexity of higher plant mitochondrial DNA organization.”

In “Master graph: an essential integrated assembly model for the plant mitogenome based on a graph-based framework,” He et al. (2023, abstract only; first author He W, not Wang; doi:10.1093/bib/bbac522) introduced a “graph-based sequence assembly toolkit (GSAT)” that constructs mitochondrial master graphs (MMGs). For rice and thale cress, the abstract reports MMG lengths of 346,562 and 358,041 bp, “including 9 and 6 contigs and 12 and 8 links, respectively,” which “could be further divided into 6 and 3 minimum master circles and 4 and 2 minimum secondary circles separately.” Only the abstract of that paper was consulted, not the full text.

## What assemblers output

Organelle assemblers that emit assembly graphs differ in how they resolve and expose alternative paths. For GetOrganelle, the abstract of Jin et al. (2020, full text) states that the toolkit “filters and disentangles the assembly graph, and produces all possible configurations of circular organelle genomes,” while the full text notes “labeled assembly graphs for user-friendly manual completion and correction.”

Oatk (Zhou et al. 2025, full text) “leverages a new search method to find the best supported path through the assembly graph,” and examines structural complexity and heteroplasmy across 195 plant species.

![Mitogenome structures from Oatk: assembly graphs for representative mitogenomes, distances between repeats, gene-count statistics and minicircle read counts.](../figures/verified_20261224/oatk2025_fig3_mitogenome_assembly_graphs.png)

*Mitogenome structures from Oatk: assembly graphs for representative mitogenomes, distances between repeats, gene-count statistics and minicircle read counts.* Zhou C, Brown M, Blaxter M et al. (2025). Oatk: a de novo assembly tool for complex plant organelle genomes. *Genome Biology* 26, Fig. 3. [doi:10.1186/s13059-025-03676-6](https://doi.org/10.1186/s13059-025-03676-6). Licence: CC BY 4.0; reproduced unchanged.

In PMAT, the README documents a `graphBuild` mode for cases in which autoMito “fails to generate the assembly graph,” stating that “you can use this command to manually select seeds for assembly.” We have not run that mode.

For grapevine specifically, Hou et al. (JIPB 2025, full text) include “Figure S1. Pan-chloroplast structure from 33 *Vitis* accessions generated using Bandage.” That figure represents a grape-specific application of graph visualization rather than a new assembler.

## Looking at the graph

Wick et al. (2015, full text) described Bandage as “interactive visualization of de novo genome assemblies.” Both the GitHub repository description and the project homepage (https://rrwick.github.io/Bandage/) give the expanded name “a Bioinformatics Application for Navigating De novo Assembly Graphs Easily,” while the README introduces Bandage as “a GUI program that allows users to interact with the assembly graphs.” The JIPB supplement cited above provides one published example on *Vitis* chloroplast graphs.

## What to report from a graph assembly

The reporting practices summarized below are drawn from the READMEs and papers already cited rather than from a protocol we ran. In GetOrganelle, the README and paper describe labeled assembly graphs together with “all possible configurations of circular organelle genomes,” while the Oatk paper describes searching for “the best supported path through the assembly graph.” When using PMAT, records should note whether `autoMito` completed or whether `graphBuild` was used to select seeds, retain the GFA/graph alongside any linearized path, and document which path was selected.

Repeat-pair and cross-repeat support counts should be taken from each tool’s own output documentation once that documentation has been opened; we do not invent a grape reporting format here. Consistent with these outputs, Figure F2 now also draws a graph-view arrow from GetOrganelle and from Oatk, not only from PMAT, because those tools also emit assembly graphs.

## Claim–source table

| Claim | Source | Quoted sentence or figure/table | What was read |
|---|---|---|---|
| Plant mtDNA should not be assumed to be one master circle | doi:10.1371/journal.pgen.1008373 | Paper title | Full text |
| Repeat recombination generates subgenomic forms | doi:10.1146/annurev-arplant-043015-112232 | Abstract sentence in chapter 1 | Abstract only |
| Graph models of the *Oenothera* mitochondrial genome | doi:10.1093/nargab/lqac027 | Paper title | Full text (PMC8969700) |
| GSAT MMGs for rice and *A. thaliana*: lengths, contig and link counts, master and secondary circles | doi:10.1093/bib/bbac522 | Abstract sentences quoted above | Abstract only |
| GetOrganelle produces all possible circular configurations and labeled graphs | doi:10.1186/s13059-020-02154-5 | Abstract and full-text workflow sentences | Full text |
| Oatk finds a best-supported path through the assembly graph | doi:10.1186/s13059-025-03676-6 | Abstract | Full text |
| PMAT `graphBuild` is the fallback when `autoMito` fails | https://github.com/bichangwei/PMAT | README | README |
| JIPB Fig. S1: pan-chloroplast structure of 33 *Vitis* accessions, drawn with Bandage | doi:10.1111/jipb.13968 | Figure S1 caption | Full text (caption); the figure image itself was not redrawn from the paper |
| Bandage: interactive visualization of de novo assembly graphs | doi:10.1093/bioinformatics/btv383 ; https://rrwick.github.io/Bandage/ ; https://github.com/rrwick/Bandage | Paper title; homepage/repo description; README intro quoted above | Full text + README + homepage wording via the repo description already logged |
