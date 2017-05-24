Using bedtools merge, we merged all peaks within 200 bp of one another. For each newly merged peak we assigned it the maximum -log(FDR) score of the original peaks. We then filtered out all peaks with -log(FDR) < 2.Using bedtools intersect with the "-u" flag, we intersected peaks with cREs and counted the number of unique peaks that overlapped at least one cRE. We repeated the analysis using a more stringent threshold of -log(FDR) > 5

This pipeline is available on github at: https://github.com/Jill-Moore/ENCODE3/blob/master/Registry-of-cREs/Analysis/Calculate-Peak-Overlap.sh
