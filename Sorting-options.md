As of v1.0.0 Panache offers multiple sorting options for the genomes in the Presence / Absence Matrix. All of them can be chosen through the "Sort the tracks" button, but may require additional files to be loaded.

![Snapshot of the sorting button](images/sortTheTracksButton.png?raw=true "Sort the tracks button")

Please find below their effects and recquirements.

- [None](#none)
- [Alphanumerical](#alphanumerical)
- [Reverse Alphanumerical](#reverse-alphanumerical)
- [Phylogenetic tree](#phylogenetic-tree)
- [Gene presence/absence search sort](#gene-presenceabsence-search-sort)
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

# Gene presence/absence search sort
This sort require you to upload a functional annotation file **(.gff)** and it allow you to sort the genome in function of the genes that you want to be present 
or absent.

When the GFF file has been uploaded (you can get more information of this format in the [Files and Formats](https://github.com/SouthGreenPlatform/panache/wiki/Files-&-formats) section of the wiki), a new sorting 
choice will be available in the button "Sort the tracks" and you will gain access to a search bar when you select it.

This search bar allow you to search any gene present in the data. Once you find the gene that you wanted you can put it in filter by clicking on it.
When a gene is in filter tou can change it presence status desired by clicking on the switch button. If there is more than one gene in filter you can start the sort with it.

![Snapshot of gene search bar](images/gene_search_screen.PNG?raw=true "Gene search bar")

The sort will compare for any gene in filter its presence status desired with its presence status in the genomes. If a genome don't have it and you looked for 
an absence status then its score will increase by one. After that, the genomes ordered by increasing score.


# Local presence/absence pattern sort
This last sort allow you to select an area with a slider. Once the area selected suit your desires, you have to push the button "Sort by local pattern". 
It will create a phylogeny between th genomes in function of the genes inside the selected area.

![Snapshot of slider button](images/sort_pattern_screen.png?raw=true "Slider button")

Here's an exemple of how it works :

![Snapshot of local presence/absence pattern sort](images/sort_pattern.png?raw=true "Local presence/absence pattern sort exemple")
