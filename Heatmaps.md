Hands on Exercises
================

Data preprocessing
------------------

Start by downloading our toy dataset from [here](https://raw.githubusercontent.com/bcfgothenburg/Hands-on/master/expression_data.txt) and save it in a folder of your choice. Now set your working directory to the one containing your data by typing the following in R console

``` r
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

Now read in the data
```
exprdata <- read.table("expression_data.txt", skip = 1,
                       sep="\t", header=TRUE, quote="")
```

The head command will let you see the first 6 rows of your data. This is quite handy when you want to check if the data was imported properly
```
head(exprdata)
```

Heatmap
-------------------

To create a heatmap we need to create a matrix that contains only the expression values

```
exprmat <- as.matrix(exprdata[, -(1:4)])
```

We add rownames to the matrix so that we can display the names of the proteins in the heatmap

```
rownames(exprmat) <- exprdata$Accession
```

Now we can plot a heatmap of the expression matrix

```
heatmap(exprmat)
```

This looks promising but let's add group names and plot it again

```
colnames(exprmat) <- rep(c("Healthy", "Sick"), each=6)
heatmap(exprmat)
```

We are looking at all the proteins so we see no obvious patterns in the heatmap. What if we plot only the the proteins where there is a significant difference between the two conditions?

```
exprmatsign <- exprmat[exprdata$Padj < 0.05, ]
heatmap(exprmatsign)
```

Customization
-------------
Load the package `RColorBrewer` for color customization. If you don't have it you can install it with the command `install.packages("RColorBrewer")`. Now let's load the package

```
library(RColorBrewer)
```

Let's look at some pre-defined color palettes
```
display.brewer.all()
```

To see colorblind friendly palettes
```
display.brewer.all(colorblindFriendly = TRUE)
```

We choose a Yellow-Orange-Red palette
```
heatmap(exprmatsign, col=brewer.pal(9, "YlOrRd"))
```

We can pick our own colors using the `colorRampPalette` function
```
mycol <- colorRampPalette(c("black", "red"))
heatmap(exprmatsign, col=mycol(25))
```

We can annotate groups with colors
```
heatmap(exprmatsign, col=mycol(25),
        ColSideColors = c("lightblue", "lightblue", "lightblue", "lightblue", "lightblue", "lightblue", "orange", "orange", "orange", "orange", "orange", "orange"))
```

a shorter variant is
```
heatmap(exprmatsign, col=mycol(25),
        ColSideColors = rep(c("lightblue", "orange"), each=6),
        margins = c(5,10))
legend("topright", fill = c("lightblue", "orange"),
       legend = c("Healthy", "Sick"))
```

Now if we want to save the heatmap in a png file we enclose the code that creates the heatmap with

```
png("heatmap.png")
...
dev.off()
```

where the dots are replaced with the actual code

```
png("heatmap.png")
heatmap(exprmatsign, col=mycol(25),
        ColSideColors = rep(c("lightblue", "orange"), each=6),
        margins = c(5,10))
legend("topright", fill = c("lightblue", "orange"),
       legend = c("Healthy", "Sick"))
dev.off()
```

The code above has now saved the heatmap to a file named heatmap.png in your working directory.

_Developed by Jari Martikainen, 2019_