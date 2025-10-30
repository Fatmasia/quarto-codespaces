# Quality Control

A detailed quality control (QC) should be an essential part of every statistical data analysis, since the quality of the data is crucial for the validity and generalizability of statistical results. The goal of quality control is not only to assess data quality, but also to verify the assumptions made or required for further data analysis. In this chapter, we address the quality control of raw data. In the case of microarray data, a second quality control after data preprocessing is necessary. We will discuss this second QC step in Chapter 4, together with pre-processing.




::: {.cell}

```{.r .cell-code}
install.packages("BiocManager")
```

::: {.cell-output .cell-output-stderr}

```
Installing package into '/home/vscode/R/x86_64-pc-linux-gnu-library/4.5'
(as 'lib' is unspecified)
```


:::

```{.r .cell-code}
BiocManager::install(c("affy", "affydata", "hgu95av2cdf",
                       "arrayQualityMetrics", "affyPLM","gridExtra"))
```

::: {.cell-output .cell-output-stderr}

```
'getOption("repos")' replaces Bioconductor standard repositories, see
'help("repositories", package = "BiocManager")' for details.
Replacement repositories:
    CRAN: https://cloud.r-project.org
```


:::

::: {.cell-output .cell-output-stderr}

```
Bioconductor version 3.21 (BiocManager 1.30.26), R 4.5.1 (2025-06-13)
```


:::

::: {.cell-output .cell-output-stderr}

```
Installing package(s) 'BiocVersion', 'affy', 'affydata', 'hgu95av2cdf',
  'arrayQualityMetrics', 'affyPLM', 'gridExtra'
```


:::

::: {.cell-output .cell-output-stderr}

```
also installing the dependencies 'sys', 'askpass', 'bit', 'curl', 'openssl', 'UCSC.utils', 'GenomeInfoDbData', 'farver', 'labeling', 'bit64', 'blob', 'pkgconfig', 'plogr', 'httr', 'plyr', 'Rcpp', 'GenomeInfoDb', 'base64', 'isoband', 'S7', 'scales', 'matrixStats', 'xtable', 'checkmate', 'htmlwidgets', 'rstudioapi', 'deldir', 'RcppEigen', 'crayon', 'generics', 'IRanges', 'DBI', 'RSQLite', 'S4Vectors', 'KEGGREST', 'hexbin', 'BeadDataPackR', 'reshape2', 'GenomicRanges', 'illuminaio', 'ggplot2', 'MatrixGenerics', 'annotate', 'data.table', 'htmlTable', 'viridisLite', 'colorspace', 'Formula', 'png', 'jpeg', 'interp', 'statmod', 'textshaping', 'XVector', 'Biostrings', 'BiocGenerics', 'Biobase', 'affyio', 'preprocessCore', 'AnnotationDbi', 'beadarray', 'genefilter', 'gridSVG', 'Hmisc', 'hwriter', 'latticeExtra', 'limma', 'RColorBrewer', 'setRNG', 'vsn', 'XML', 'svglite', 'gcrma', 'gtable'
```


:::

::: {.cell-output .cell-output-stderr}

```
Warning in install.packages(...): installation of package 'preprocessCore' had
non-zero exit status
```


:::

::: {.cell-output .cell-output-stderr}

```
Installation paths not writeable, unable to update packages
  path: /opt/R/4.5.1/lib/R/library
  packages:
    boot, Matrix
```


:::

::: {.cell-output .cell-output-stderr}

```
Old packages: 'xml2'
```


:::
:::


Next, we load the example dataset `Dilution` from the `affydata` package (Gautier, 2011). This dataset consists of four *Human Genome U95 Type A GeneChips (HG-U95A)*. The abbreviation U95 refers to Build 95 of UniGene (NCBI, 2012), which was used to define the probe sets on this array. For the four arrays, two types of complementary RNA (cRNA) samples were hybridized: the letter A represents human liver tissue, and B refers to a cell line derived from the central nervous system. The numbers 10 and 20 indicate the amount of starting material used—specifically, 10 µg and 20 µg of total RNA. This dataset is used to demonstrate dilution effects and perform quality control on microarray data.

The following code loads the necessary packages and dataset:


::: {.cell}

```{.r .cell-code}
#Load necessary libraries
library(affy)               # Handles Affymetrix microarray data processing
library(affydata)           # Provides the Dilution dataset for demonstration
```

::: {.cell-output .cell-output-stdout}

```
     Package    LibPath                                          Item      
[1,] "affydata" "/home/vscode/R/x86_64-pc-linux-gnu-library/4.5" "Dilution"
     Title                        
[1,] "AffyBatch instance Dilution"
```


:::

```{.r .cell-code}
library(hgu95av2cdf)        # Chip definition file for HG-U95Av2 arrays
library(arrayQualityMetrics) # Generates comprehensive quality control reports
library(affyPLM)            # Provides NUSE and RLE metrics for additional QC
library(gridExtra)          # For rendering tables in plots (replaces titlePage)
```
:::

