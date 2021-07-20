## Display management

From a representation point of view, there is no maximum number of genomes since only a small portion of the Presence/Absence matrix is visible at any given time, focusing on the summary information tracks that will always be visible. Actually, the amount of blocks visible at any moment is depending on the zoom level, and users screen size. The zoom level defines a range of values for how much space a nucleotide should take in pixel, with a min and max values calculated with the following equation:

`minNtWidthInPixel = (displayWindowWidth * nbOfBlocksInCurrentChrom) / (maxNbOfBlocksToDisplay * lastNtOfChrom)`

With
* minNtWidthInPixel: the minimum display size in pixel of a nucleotide
* displayWindowWidth : the width in pixel available for the display of the Presence / Absence matrix
* nbOfBlocksInCurrentChrom: the number of blocks in the panchromosome currently being displayed
* maxNbOfBlocksToDisplay : the maximum number of pangenomic blocks that should be visible on screen
* lastNtOfChrom: the last nucleotidic coordinate of the panchromosome currently being displayed

Zoom values are therefore linked to the mean width of the pangenomic blocks, and adapted to the screen size so that a certain amount of blocks is visible. This amount may be exceeded or not reached depending on the distribution of blocks locally. The minNbOfBlocksToDisplay and maxNbOfBlocksToDisplay are arbitrarily set at 10 and 200 respectively. The default zoom value is calculated as the mean of minNtWidthInPixel and maxNtWidthInPixel. We chose to limit the max number of features visible at any time for performance, as displaying many SVGs at once is resource consuming.

## Dataset limitations

Panache does show some limits with regards to the size of the dataset. Currently, the full dataset in RAM memory and limitations come from the computer capacities on the client side. We tried with real datasets with respectively 15, 40, 50, 84, 163 and 491 genomes, and encountered memory issues during the loading of the biggest one. 

To be more precise, we ran tests with simulated datasets of various sizes (number of genomes, chromosomes and blocks per chromosome) for a better assessment of their impact on loading times and delays for interactive tasks (navigation on the miniature, changing the chromosome on display). 

From our tests, Panache was proved to be functional with about 200 individuals displaying 1000 blocks by chromosome (~5Mb) or 163 rice genome with 2983 blocks by chromosome (~13Mb). Future developments will address this limitation. 
