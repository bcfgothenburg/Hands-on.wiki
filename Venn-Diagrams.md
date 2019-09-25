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
exprdata <- read.table("expression_data.txt", skip=1,
                       sep="\t", header=TRUE, quote="")
```

The head command will let you see the first 6 rows of your data. This is quite handy when you want to check if the data was imported properly
```
head(exprdata)
```

Venn Diagram
-------------------

Start by loading the VennDiagram package:
```
#install.packages("VennDiagram")
install.packages("VennDiagram")
```

If you don't have it installed you can install it by uncommenting the first line which is done by removing the hashtag (#).

We are going to use the `venn.diagram` function so let's take a look at the documentation

```
?venn.diagram
```

The first argument _**x**_ is _**A list of vectors (e.g., integers, chars), with each component corresponding to a separate circle in the Venn diagram**_. The second argument _**filename**_ is the _**Filename for image output, or if NULL returns the grid object itself**_