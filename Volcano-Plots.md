In this exercise we will use a dataset available from https://combine-australia.github.io/RNAseq-R/06-rnaseq-day1.html

The main analysis has already been performed and you can download the `MArrayLM` object as an `rds` file from [here](https://raw.githubusercontent.com/bcfgothenburg/Hands-on/master/fit2.rds)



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


## Limma

For the next step you also need the R package `limma`. This package is installed using a different function.



```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("limma")
```

Next, you need to load the package:


```r
library(limma)
```

to see the most significant genes from the analysis you can type


```r
topTable(fit,coef="L.PregVsLac",sort.by="p")
```

In the later steps we will use this table, but then we want the statistics for all genes, instead of just the top 10. For this we type


```r
limma.res<- topTable(fit,coef="L.PregVsLac",sort.by="p",n="Inf")
```

Now it´s time to make the first Volcano plot:


```r
volcanoplot(fit,coef=1,
            highlight=100,
            names=fit$genes$SYMBOL)
```

If you want to save your plot you type 


```r
jpeg("VolcanoLimma.jpeg")
volcanoplot(fit,coef=1,
            highlight=100,
            names=fit$genes$SYMBOL)
dev.off()
```

Here the top 100 significant genes are highlighted in blue. If we want to highlight all genes with an adjusted p-value below 0.05 we first calculate how many they are:


```r
n <- sum(limma.res$adj.P.Val < 0.01)
```

Now you can redo the volcano plot


```r
volcanoplot(fit,coef=1,
            highlight=n,
            names=fit$genes$SYMBOL)
```

Above we highlighted genes with a significant p-value, but now we want to exclude the ones with a low FoldChange from the highligted ones

The `volcanoplot` function in `limma` is not the best option for this, so now we will try another R package.

## Enhanced Volcano

First you need to install the package `EnhancedVolcano`


```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("EnhancedVolcano")
```

Then load the package 


```r
library(EnhancedVolcano)
```

and make the new Volcano Plot


```r
EnhancedVolcano(limma.res,
    lab = limma.res$SYMBOL,
    x = 'logFC',
    y = 'P.Value'
    )
```


In the above plot we used an implicit (default value) cutoff for p-value of 0.05 and cutoff for log Fold Change of 2. Now we want to adjust the cutoffs to 0.01 for p-values and 3 for log Fold Change

```r
EnhancedVolcano(limma.res,
    lab = limma.res$SYMBOL,
    x = 'logFC',
    y = 'P.Value',
    pCutoff = 0.01,
    FCcutoff = 3
    )
```

Now if you want to save this plot you can type

```r
ggsave("volcanoEnhanced.pdf")
```

## If you have time: ggplot2

`ggplot2` is not a package specific for Volcano plots, but a general plotting package. It was probably already installed and loaded with `EnhancedVolcano`. If not you can install it with 


```r
install.packages("ggplot2")
library(ggplot2)
```

You will also need the R package `dplyr`, install it with

```r
install.packages("dplyr")
```

The first step of making a Volcano plot in `ggplot2` is to make a scatterplot with log Fold Change on the x-axis and log p-value on y-axis


```r
ggplot(limma.res, aes(x=logFC, y=-log2(P.Value))) + geom_point()
```

Next we want to categorize the genes according to significance and fold change:


```r
library(dplyr)
```

```r
limma.res2<-limma.res %>% mutate(sig=adj.P.Val<0.01) %>%
  mutate(FCsign=sign(logFC)) %>%
  mutate(color=factor(sig*FCsign))
```

Now the `data.frame` `limma.res2` will have a column named `color` with values

* -1 for downregulated (p-value below 0.01 and logFC > 0) 
* 0 for non-significant (p-value above 0.01) 
* 1 for upregulated (p-value below 0.01 and logFC < 0) 

Now make a new plot with different colors for up and down-regulated, we want the up-regulated genes to be colored red, the down-regulated as blue and the non-significant as grey


```r
ggplot(limma.res2, aes(x=logFC, y=-log2(P.Value), color=color)) + 
  geom_point()+
  scale_color_manual(values = c("blue", "grey","red"))
```

If you want to save this plot you can use the same function as for the `EnhancedVolcano`. Now try to save it in a different file format.


```r
ggsave("volcanoGGplot.tiff")
```

If you want to also add a more stringent cutoff on the fold change you can


```r
limma.res3<-limma.res %>% mutate(sig=adj.P.Val<0.01) %>%
  mutate(FCsign=if_else(logFC< -2, -1, if_else(logFC>2,1,0))) %>%
  mutate(color=factor(sig*FCsign))
```


```r
ggplot(limma.res3, aes(x=logFC, y=-log2(P.Value), color=color)) + 
  geom_point()+
  scale_color_manual(values = c("blue", "grey","red"))
```

You now have files in your working directory containing 3 different Volcano plots created using 3 different functions from the same analysis results.

_Developed by Malin Östensson, 2019_