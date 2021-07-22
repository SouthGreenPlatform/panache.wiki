As of v1.0.0 Panache offers multiple sorting options for the genomes in the Presence / Absence Matrix. All of them can be chosen through the "Sort the tracks" button, but may require additional files to be loaded.

![Snapshot of the sorting button](images/sortTheTracksButton.png?raw=true "Sort the tracks button")

Please find below their effects and recquirements.

- [None](#none)
- [Alphanumerical](#alphanumerical)
- [Reverse Alphanumerical](#reverse-alphanumerical)
- [Phylogenetic tree](#phylogenetic-tree)
- [Gene presence/absence search](#gene-presenceabsence-search)
- [Local PAV pattern](#local-PAV-pattern)

# None

Sorting option that returns genomes in their original order of appearance within the [pangenome file](https://github.com/SouthGreenPlatform/panache/wiki/Files-&-formats#pangenome-file---tsv-pav-).

# Alphanumerical

Offers an alphanumerical sort following certain criterias: 

- Case insensitive
- Numbers first
- Numeric sequences count as integers, ordered increasingly

Below is an exemple of these criterias in action:

![Snapshot of example of the alphanumerical option in action](images/sort_alpha.png?raw=true "This would order genome names as follows: 'g0en1', 'gen5', 'GEN7', 'GEN08', 'gEn48'")

# Reverse alphanumerical

Same as the [Alphanumerical](#alphanumerical) option, but reversed.

# Phylogenetic tree

*Only available when a [newick file **(.nwk)**](https://github.com/SouthGreenPlatform/panache/wiki/Files-&-formats#newick-tree---nwk-tree-) is uploaded.*

This option will order the genomes according to their positions in the provided hierarchical tree, following the pre-established clusters.

![Snapshot the phylogenetic sort when applied](images/Sort_PhylogeneticTree.png?raw=true "Schema of the phylogenetic sort in action")

The phylogenetic tree can be toggled on and off thanks to the "Display phylogenetic tree" button. Please note that it has to be toggled off if you wish to use another sorting order.

![Snapshot of the phylogenetic tree display button](images/Sort_PhylogeneticTree_DisplayButton.png?raw=true "Phylogenetic tree display button")

# Gene presence/absence search

**DISCLAIMER: for now, this sorting options only works when the pangenome file is built with the same genes that are annotated in the gff file. Further work will extend this sorting option to cases were blocks and annotations do not share their coordinates.**

*Only available when a [gff3 file](https://github.com/SouthGreenPlatform/panache/wiki/Files-&-formats#functional-annotation-file---gff) is uploaded.*

When selected, a search bar si made available through the "Choose gene" buttonn, where the user can input the ID of a gene of their choice from anywhere in the pangenome. A tag will be created for the gene, and the user can then toggle its desired status, between presence and absence.

![Snapshot of genes tags used with the banana demo file](images/Sort_GenePAV_Tags.png?raw=true "Each tag can be switched to present or absent, or removed on the fly.")

Once all tags are choosen, the sort button will consider the tags as criterias and calculate a matching score for each genome. Genomes will be ordered from top to bottom based on their matching scores, best first.

The scores are available within a tooltip by hovering the "Information about search" button once the sorting is completed.

![Snapshot the tooltip detailing the scores](images/Sort_GenePAV_ScoresDetail.png?raw=true "Matching scores for each genome are shown as percentage of correspondance, best first.")

# Local PAV pattern

Orders genomes with a Hierarchical Agglomerative Clustering (HAC) based on presence / absence motifs in a selected region. When chosen, a slider appears on screen and can be used to delimit the region for the calculation of the hierarchy.*
Genomes will be grouped based on their similarities of succession of presence and absence within the selected region, and ordered accordingly on screen.

![Before / After snapshot of a local PAV pattern sorting](images/Sort_LocalPAVPattern_BeforeAfter.png?raw=true "Genomes are reordered based on the motifs of presence absence within the delimited area.")

CAUTION: Only the blocks that are fully within the chosen range will be considered when clustering.

Our HAC algorithm, implemented with the library [greenelab/hclust](https://github.com/greenelab/hclust), uses a [Simple Matching coefficient](https://en.wikipedia.org/wiki/Simple_matching_coefficient) (which gives the same weight to matching absences than to matching presences) for the calculation of the dissimilarity matrix, and [UPGMA - Unweighted Pair-Groups Method Average](https://en.wikipedia.org/wiki/UPGMA) for the clustering.
More about hierarchical clustering [here](http://www.alanfielding.co.uk/multivar/ca.htm), with helpful explanation and examples.
