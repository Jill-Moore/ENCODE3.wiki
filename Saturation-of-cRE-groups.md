To determine the relative saturation of cREs with Promoter-like, Enhancer-like or CTCF-only signatures, we used 21 cell types that have all four core epigenomic marks (DNase, H3K4me3, H3K27ac, and CTCF). For X in range from 1 to 21, we randomly selected X cell types 100 times. For each selection, we calculated the number of unique cREs in each of the following categories: promoter-like, enhancer-like, and ctcf-only signatures. Then, using a custom R script (adapted from X and X during ENCODE) we calculated 95% saturation for each curve using a Weibull distribution.

<p align="center">

<img src="https://dl.dropboxusercontent.com/s/erm2ye770d0l8re/Saturation.hg19.cREs.png?dl=0" alt="alt text" width="300" height="250" align="middle">
</p>


***


[Link to Pipeline](https://github.com/Jill-Moore/ENCODE3/blob/master/Registry-of-cREs/Analysis/Run-Calculate-cRE-Saturation.sh)

