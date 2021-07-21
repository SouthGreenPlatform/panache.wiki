As of v1.0.0 Panache offers multiple sorting options for the genomes in the Presence / Absence Matrix. All of them can be chosen through the "Sort the tracks" button, but may require additional files to be loaded.

![Snapshot of the sorting button](images/sortTheTracksButton.png?raw=true "Sort the tracks button")

Please find below their effects and recquirements.

- [None](#none)
- [Alphanumerical](#alphanumerical)
- [Reverse Alphanumerical](#reverse-alphanumerical)
- [Phylogenetic tree](#phylogenetic-tree)
- [Gene presence/absence search](#gene-presenceabsence-search)
- [Local presence/absence pattern sort](#local-presenceabsence-pattern-sort)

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

When selected, it displays a search bar where the user can input the ID of a gene of their choice, from anywhere in the pangenome. A tag will be created for the gene, and the user can then toggle its desired status, between presence and absence.

![Snapshot of gene search bar](images/gene_search_screen.PNG?raw=true "Gene search bar")

Once all tags are choosen, the sort button will consider the tags as criterias and calculate a matching score for each genome. Genomes will be ordered from top to bottom based on their matching scores, best first.

![Snapshot of genes tags used with the banana demo file](images/Sort_GenePAV_Tags.png?raw=true "Each tag can be switched to present or absent, or removed on the fly.")

The scores are available within a tooltip by hovering the "Information about search" button once the sorting is completed.

![Snapshot the tooltip detailing the scores](images/Sort_GenePAV_ScoresDetail.png?raw=true "Matching scores for each genome are shown as percentage of correspondance, best first.")

# Local presence/absence pattern sort
This last sort allow you to select an area with a slider. Once the area selected suit your desires, you have to push the button "Sort by local pattern". 
It will create a phylogeny between th genomes in function of the genes inside the selected area.

![Snapshot of slider button](images/sort_pattern_screen.png?raw=true "Slider button")

Here's an exemple of how it works :

![Snapshot of local presence/absence pattern sort](images/sort_pattern.png?raw=true "Local presence/absence pattern sort exemple")
