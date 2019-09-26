Ooops! Content will be available at the end of the session ;-)

/Jari

Hands on Exercises
================

Data preprocessing
------------------

Start by downloading our toy dataset from [here](https://raw.githubusercontent.com/bcfgothenburg/Hands-on/master/toydata.txt) and save it in a folder of your choice. Now set your working directory to the one containing your data by typing the following in R console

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
exprdata <- read.table("toydata.txt", header = TRUE, sep="\t")
```

The head command will let you see the first 6 rows of your data. This is quite handy when you want to check if the data was imported properly
```
head(exprdata)
```

You should see that the expression data consists of three groups (CTRL, LOW and HIGH) with 3 samples in each group. It also contains p-values for groupwise comparisons. The task is to create a venn diagram using only the significant proteins from each comparison.

Venn Diagram
-------------------

Start by loading the VennDiagram package
```
#install.packages("VennDiagram")
install.packages("VennDiagram")
```

If you don't have it installed you can install it by uncommenting the first line which is done by removing the hashtag (#).

We are going to use the `venn.diagram` function so let's take a look at the documentation

```
?venn.diagram
```


```
# Make A Venn Diagram
# 
# This function takes a list and creates a publication-quality TIFF Venn Diagram
# 
# Usage
# venn.diagram(x, filename, height = 3000, width = 3000, resolution =
#     500, imagetype = "tiff", units = "px", compression =
#     "lzw", na = "stop", main = NULL, sub = NULL, main.pos
#     = c(0.5, 1.05), main.fontface = "plain",
#     main.fontfamily = "serif", main.col = "black",
#     main.cex = 1, main.just = c(0.5, 1), sub.pos = c(0.5,
#     1.05), sub.fontface = "plain", sub.fontfamily =
#     "serif", sub.col = "black", sub.cex = 1, sub.just =
#     c(0.5, 1), category.names = names(x), force.unique =
#     TRUE, print.mode = "raw", sigdigs = 3, direct.area =
#     FALSE, area.vector = 0, hyper.test = FALSE, total.population = NULL, 
#     lower.tail = TRUE, ...)
# 
# Arguments
# x           A list of vectors (e.g., integers, chars), with each component corresponding to a separate circle in the Venn diagram
# 
# filename    Filename for image output, or if NULL returns the grid object itself
```

The first two arguments, _x_ and _filename_, have no pre-specified default values so we have to specify them. But first, let's scroll down to _Examples_ in the documentation. We try the first example
```
venn.diagram(list(A = 1:150, B = 121:170), "Venn_2set_simple.tiff")
```

and we try the second example as well
```
venn.diagram(list(A = 1:150, B = 121:170, C = 101:200), "Venn_3set_simple.tiff")
```

The two lines above saved the plots in your working directory. Now we know how the function works and we're set for using it on our data which is stored in the object `exprdata`. We start by creating a list of vectors where every vector contains the accession names of proteins that were significant in each comparison between the groups

```
acclist <- list("LOW vs CTRL" = exprdata$Accession[exprdata$P_LOW_CTRL<0.05],
               "HIGH vs CTRL" = exprdata$Accession[exprdata$P_HIGH_CTRL<0.05],
               "LOW vs HIGH" = exprdata$Accession[exprdata$P_LOW_HIGH<0.05])
```

We call the function with acclist and filename set to null so that we can display it on the screen instead of saving it on the disk
```
vd <- venn.diagram(acclist, NULL)
grid.newpage()
grid.draw(vd)
```

Customization
-------------
How can we customize the venn diagram by adding colors etc? Let's take a look at the documentation again!

```
# Details
# 
# Argument    Venn Sizes  Class       Description
# lwd         1,2,3,4,5   numeric     Vector giving the width of each circle's circumference
# lty         1,2,3,4,5   numeric     Vector giving the dash pattern of each circle's circumference
# col         1,2,3,4,5   character   Vector giving the colour of each circle's circumference
# fill        1,2,3,4,5   character   Vector giving the colour of each circle's area
# alpha       1,2,3,4,5   numeric     Vector giving the alpha transparency of each circle's area
# label.col   1,2,3,4,5   character   Vector giving the colour for each area label (length = 1/3/7/15 based on set-number)
# cex         1,2,3,4,5   numeric     Vector giving the size for each area label (length = 1/3/7/15 based on set-number)
# fontface    1,2,3,4,5   character   Vector giving the fontface for each area label (length = 1/3/7/15 based on set-number)
# fontfamily  1,2,3,4,5   character   Vector giving the fontfamily for each area label (length = 1/3/7/15 based on set-number)
```

There are way more options than the ones listed above but let's go with adding some colors, alpha transparency and removal of the borders around the circles

```
vd <- venn.diagram(acclist, NULL, fill=c("red", "green", "blue"), alpha=0.2, lwd=0)
grid.newpage()
grid.draw(vd)
```

Say that we're happy with the results and want to save the plot in a png-file. We achieve this by specifying a `filename` and setting `imagetype="png"`
```
venn.diagram(acclist, "FinalVennDiagram.png", imagetype="png", fill=c("red", "green", "blue"), alpha=0.2, lwd=0)
```

After having opened the saved file we notice that parts of the text are outside the image. We can add some whitespace by using the margin argument

```
venn.diagram(acclist, "FinalVennDiagram.png", imagetype="png", fill=c("red", "green", "blue"), alpha=0.2, lwd=0, margin=0.05)
```

What if we want to have identifiers in specific subsets? Use `intersect` or `union`

```
intersect(exprdata$Accession[exprdata$P_LOW_CTRL<0.05], 
          exprdata$Accession[exprdata$P_HIGH_CTRL<0.05])

intersect(exprdata$Accession[exprdata$P_LOW_CTRL<0.05], 
          intersect(exprdata$Accession[exprdata$P_LOW_HIGH<0.05], exprdata$Accession[exprdata$P_HIGH_CTRL<0.05]))
```


Note: If you already have all the counts for the venn diagram you can use the functions `draw.pairwise.venn` and `draw.triple.venn` from the VennDiagram package. These functions require you to specify the counts in each set and their intersections. The first example from the documentation for the `draw.pairwise.venn` function is

```
venn.plot <- draw.pairwise.venn(100, 70, 30, c("First", "Second"));
grid.newpage();
grid.draw(venn.plot)
```


_Developed by Jari Martikainen, 2019_