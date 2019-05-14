In this exercise we will use a dataset available from https://combine-australia.github.io/RNAseq-R/06-rnaseq-day1.html

The main analysis has already been performed and you can download the `MArrayLM` object as an `rds` file from [here](https://github.com/bcfgothenburg/Hands-on/blob/master/fit2.rds)

## Data Preprocessing

### Set Working Directory

Now set your working directory to the one containing your data by typing the following in R console


```r
setwd("/the/path/to/your/folder/")
```

**Note:** In Windows, when specifying a directory path in R you will get an error if the directory path contains a backslash. If you saved your data to `c:\myprojects\project1` then you have two options:

* Use two backslashes instead of a single one:

``` r
setwd("c:\\myprojects\\project1")
```

* Use a forward slash:

``` r
setwd("c:/myprojects/project1")
```

* or in Rstudio, click on *Session - Set Working Directory - Choose directory* and browse to the directory where you have your file 

### Read the data

To read the downloaded data into R you need the R package `readr`, this package can be installed by typing 


```r
install.packages("readr")
```

in the console.

Now load the installed package 


```r
library(readr)
```

and read in the data


```r
fit<-read_rds("fit2.rds")
```
