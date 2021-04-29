# Input files & formats

Here you will find what are the requested and optional files taken into account by Panache, as well as information on how to format them.

## Pangenome File - .tsv, .pav ...

### Syntax example

Panache's main input file is a *tsv* (*Tab Separated Values*) file that combines features from both a *bed* format and a presence/absence matrix. It lists pangenomic blocks positionned on a linear coordinate system (from either one of the genomes, a pan reference or a flatten graph). Below is an overview of accepted syntaxes:

| #Chromosome  | FeatureStart | FeatureStop |   Sequence_IUPAC_Plus    |             SimilarBlocks              | Function  |  Geno1  | gen_2 |  genomeThree  |
|:-------------|:-------------|:------------|:-------------------------|:---------------------------------------|:----------|:--------|:------|:--------------|
| 1            | 45           | 56          | .                        | .                                      | 0         | 1       | 1     | 0             |
| 1            | 56           | 78          | .                        | .                                      | 7         | 0       | 0     | 23            |
| 1            | 210          | 230         | ATTCNNatTWCCAGgaGATT     | .                                      | 4         | 16      | 0     | 17            |
| chr2         | 30           | 43          | CAGWggTGACNNT            | chr2:30:43;C_Four:120:133              | 3         | 12      | 1     | 1             |
| chr2         | 74           | 96          | tTTAGAaANNNAATAAGgACTAC  | chr2:74:96;C_Four:133:155;chrom-5:0:23 | 5         | 0       | 25    | 6             |
| Chromosome3  | 780          | 789         | TATacGTGN                | .                                      | 0         | 1       | 1     | 1             |
| C_Four       | 120          | 133         | CAGWggTGACNNT            | chr2:30:43;C_Four:120:133              | 3         | 0       | 0     | 0             |
| C_Four       | 133          | 155         | tTTAGAaANNNTTTAAGgACTAC  | chr2:74:96;C_Four:133:155;chrom-5:0:23 | 5         | aGeneID | 0     | anotherGeneID |
| chrom-5      | 0            | 23          | tTTAGAaANNTTTAAGgACTACAA | chr2:74:96;C_Four:133:155;chrom-5:0:23 | 5         | 1       | 1     | 0             |
| chrom-5      | 345          | 351         | ATTACA                   | .                                      | 7         | 0       | 1     | 1             |

For better results, **please check that yours is sorted** according to the 'Chromosome' then 'FeatureStart' columns, in growing order. Blocks may not be consecutive. Overlapping blocks are allowed, however this may not be easily visible in the final representation. For more details about each column, see below... (Coming soon)