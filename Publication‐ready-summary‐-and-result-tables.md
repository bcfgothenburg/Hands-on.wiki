Hands on Exercises Publication‐ready summary‐ and result tables
================
## Packages

First we install and load all the required packages:

```{R}

install.packages("gtsummary")
install.packages("dplyr")
install.packages("flextable")
install.packages("ggplot2")

library(gtsummary)
library(dplyr)
library(flextable)
library(ggplot2)
```


gtsummary is an R package that simplifies the creation of elegant and publication-ready summary and regression tables. It automates the calculation of descriptive statistics and allows for easy customization of table appearance, footnotes, and headers. The package works seamlessly with the tidyverse, making it a powerful tool for data analysis and reporting.
For these exercises, we will use the built-in trial dataset from the gtsummary package. This dataset contains demographic and clinical information for 200 patients.