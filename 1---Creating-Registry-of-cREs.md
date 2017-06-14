### Step #1: Creating rDHSs

We selected all DNase-seq datasets as of February 1, 2017 with Hotspot2 calls on the hg19 and mm10 genomes (Supplementary Table SX). For each dataset, we calculated the z-score of the log of the DNase signal across the DHSs  (For explanation of Z-score of Log(Signal) please see below). We then selected all DHSs with a FDR > 0.1% (48M for human, 8.6M for mouse). To cluster and select a rDHS, we modified a script written by Robert Thurman from John Stam's lab. This script iteratively clusters and reports rDHSs by selecting the DHS with the largest value in column 5. In our pipeline we selected rDHSs using the Z-score of log signal for all DHSs in that cell-type.


***



### Step #2: Calculating Epigenomic Signal Across rDHSs

For each rDHS, we wanted to calculate the average, DNase, H3K4me3, H3K27ac, and CTCF signal across all cell/tissue types. However, in order to compare these signals we needed to develop a method for normalizing the signals. There were two main motivations for normalization:
To compare signal across assays: The uniform processing pipelines produce different signal files for DNase pipeline compared to the ChIP-seq pipelines. DNase signal files are raw read counts whereas ChIP-seq signal files are the Fold Change over Controls. Therefore, we needed a method to control for the sequencing depth of the DNase experiments and make the results in the same "space" as the ChIP-seq signal
Compare across cell types: Even for ChIP-seq assays where the signal is normalized using a control experiment, there is a lot of variation in the range of values for signal. For example, in Supplementary Fig. 39a we show the distribution of average H3K27ac signal for 100k randomly selected rDHSs across 5 different cell-types. Even though these datasets were processed uniformly, it is apparent that the range of values covered by each of the datasets is different. By taking the log of this signal (Supplementary Fig. 39b) we observe that individually each of the datasets roughly follow a normal distribution. Therefore, we decided to convert each log(signal)value into a Z-score, enabling us to compare signal values across cell-types and assays (Supplementary Fig. 39c).
Therefore, for each rDHS we calculated the Z-score of log(signal). 
 
To implement this method we used the UCSC tool bigWigAverageOverBed to extract the average signal for each cRE (across the entire cRE for DNase and CTCF, across the entire cRE ± 1kb for H3K4me3 and H3K27ac). Then, using a custom python script we took the log of these signals and calculated a Z-score for each rDHS compared to all other rDHSs. rDHSs with a raw signal of 0 were assigned a z-score of -10.


***


### Step #3: Classifying cREs
In order to classify cREs as having Promoter-like, Enhancer-like, or CTCF-only signatures, we first calculated the DNase, H3K4me3, H3K27ac, and CTCF max Z-scores across all cell/tissue types. Then using these maxZ scores and distance from GENCODE V19 TSSs we classified cREs into 3 cell-type agnostic categories using the decision tree in Fig. 4a. For rDHSs that were classified as Promoter-like, Enhancer-like, or CTCF-only we assigned cRE accession. rDHS that were not classified in any of these categories were discarded.
