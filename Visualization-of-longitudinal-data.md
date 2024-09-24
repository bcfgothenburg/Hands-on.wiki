Hands on Exercises Visualization of longitudinal data
================
## Packages

First we install and load all the required packages:

```{R}
# tidyverse
install.packages("tidyverse")

library(tidyverse)
```

We will use a longitudinal dataset from the article ["A Primer in Longitudinal Data Analysis", by G. Fitzmaurice and C. Ravichandran (2008), Circulation, 118(19), p. 2005-2010.](https://www.ahajournals.org/doi/pdf/10.1161/CIRCULATIONAHA.107.714618). It contains data of toddlers that were exposed to lead and treated with a chelation treatment with succimer (A) or placebo (P). Blood lead level samples were drawn at baseline (week 0), week 1, week 4 and week 6. The columns in the dataset are _id_, _treatment_, _time_0_, _time_1_, _time_4_ and _time_6_.

## Visualization of longitudinal data

You can download the data from [here](https://raw.githubusercontent.com/bcfgothenburg/Hands-on/refs/heads/master/lead.txt) and read it from the disk if you want but we will skip that part and read it directly from the web using the function `read_csv`

``` r
lead <- read_csv("https://raw.githubusercontent.com/bcfgothenburg/Hands-on/refs/heads/master/lead.txt")
```

### Exercises

**Exercise:** The first step is to get to know the data by using `head()` on the dataset `lead`

<details>
  <summary>Solution</summary>
  
  
  ```R
  head(lead)
  ```
</details>

**Exercise:** The data is in wide format (_id, treatment, time_0, time_1, time_4, time_6_) and we will transform it to long format (_id, treatment, name, value_) by piping `lead` to the function `pivot_longer` with the argument `cols = time_0:time_6` which specifies that the columns _time_0_ to _time_6_ are to be pivoted into longer format. Store the transformed data in an object named `lead_long`. Click [here](https://tidyr.tidyverse.org/reference/pivot_longer.html#ref-examples) to see an example of `pivot_longer` in action. The Example sections in R help files are often very helpful.

<details>
  <summary>Solution</summary>
  
  
  ```R
  lead_long <- lead %>%
    pivot_longer(cols = time_0:time_6)
  ```
</details>

**Exercise:** Have a look at the `pca_iris` object applying the `plot` function and the `summary` function on it. What do you see?

<details>
  <summary>Solution</summary>
  
  
  ```R
  plot(pca_iris)
  summary(pca_iris)

  # The plot is called a Scree plot and gives information about which components have the largest amount of variance explained.
  # In this plot you can see that first two components explain the most of the variation in the data.
  # Note that this can also be seen by looking at the Cumulative Proportion in the summary
  ```
</details>

**Exercise:** `pca_iris$x` contains all the principal components. `pca_iris$x[,1:2]` extracts the first two principal components. Plot these using the base R `plot` function with the argument `col = iris$Species` to color the points according to the species variable.

<details>
  <summary>Solution</summary>
  
  
  ```R
  plot(pca_iris$x[,1:2], col=iris$Species)
  ```
</details>

**Exercise:** As usual there is a better way to do this using a package developed for this purpose. Now use the `autoplot` function from the `ggfortify` package. HINT: Type `?autoplot.prcomp` in the console for examples and documentation.

<details>
  <summary>Solution</summary>
  
  
  ```R
  pca_iris %>%
    autoplot(data=iris, colour="Species")
  ```
</details>

**Exercise:** To make it publication ready plots we add the layers `theme_classic()` and `theme(aspect.ratio=1)` to the plot. We also specify the colors manually by adding the layer `scale_color_manual(values=c("royalblue", "red2", "green4"))`

<details>
  <summary>Solution</summary>
  
  
  ```R
  pca_iris %>%
    autoplot(data=iris, colour="Species") +
    theme_classic() +
    theme(aspect.ratio=1) +
    scale_color_manual(values=c("royalblue", "red2", "green4"))
  ```
</details>

**Exercise:** If there are obvious outliers it can be good idea to label the points with a label e.g. sample id to identify the outlying samples. We do this by adding the arguments `label=TRUE`, `label.repel=TRUE` within the autoplot call

<details>
  <summary>Solution</summary>
  
  
  ```R
  pca_iris %>%
    autoplot(data=iris, colour="Species", label=TRUE, label.repel=TRUE) +
    theme_classic() +
    theme(aspect.ratio=1) +
    scale_color_manual(values=c("royalblue", "red2", "green4"))
  ```
</details>

**Exercise:** Now let's have a look the package `factoextra` that contains some handy functions for visualizing PCA results. We recreate the Scree plot by using the function `fviz_eig` on the `pca_iris` object together with the argument `addlabels=TRUE` which adds percentages on top of each bar.

<details>
  <summary>Solution</summary>
  
  
  ```R
  library(factoextra)

  fviz_eig(pca_iris, addlabels = TRUE)
  ```
</details>

**Exercise:** A PCA plot can also be used to visualize the loadings. This a handy way of visualizing which variables correlate. We can use the function `fviz_pca_var` on `pca_iris` for this purpose. Use the argument `repel = TRUE` so the variable labels do not overlap.

<details>
  <summary>Solution</summary>
  
  
  ```R
  fviz_pca_var(pca_iris, repel = TRUE)
  ```
</details>

**Exercise:** The `factoextra` package has also a function for generating PCA plots that is highly customizable. Use the function `fviz_pca_ind` on `pca_iris` together with the arguments `col.ind = iris$Species`, `repel = TRUE` and `geom = "point"`

<details>
  <summary>Solution</summary>
  
  
  ```R
  fviz_pca_ind(pca_iris,
               col.ind = iris$Species,
               repel = TRUE,    # Avoid text overlapping
               geom = "point"
  )
  ```
</details>

**Exercise:** To visualize clusters defined by a grouping variable more clearly one can add ellipses around the groups by adding the argument `addEllipses = TRUE` to the previous code

<details>
  <summary>Solution</summary>
  
  
  ```R
  fviz_pca_ind(pca_iris,
               col.ind = iris$Species,
               repel = TRUE,    # Avoid text overlapping
               addEllipses = TRUE,
               geom = "point"
  )
  ```
</details>

## PLS

**Exercise:** The power horse is the `opls` function from the `ropls` package. The `opls` function expects the same data structure as input as for the PCA, i.e only numerical variables together with a second argument that contains the group information (response to be modelled). Save the opls result to an object called pls_iris HINT: Type `?opls` in the console for examples and documentation.

<details>
  <summary>Solution</summary>
  
  
  ```R
  pls_iris <-
    iris %>%
    select(-Species) %>%
    opls(iris$Species)
  ```
</details>

**Exercise:** The score plot on the bottom right is usually the most interesting plot so we plot the object `plsda_iris` with the argument `typeVc = "x-score"` to only plot the score plot.

<details>
  <summary>Solution</summary>
  
  
  ```R
  plot(plsda_iris, typeVc = "x-score")
  ```
</details>

**Exercise:** We can customize the score plot by specifying color, size and shape. The argument for setting color is `parPaletteVc` and the argument for size is `parCexN`. Set the former equal to `c("royalblue", "red2", "green4")` and the latter equal to `1.5`. The argument for shape is `parLabVc` and set it to `rep(c("*", "+", "x"), each=50)`

<details>
  <summary>Solution</summary>
  
  
  ```R
  plot(plsda_iris, 
       typeVc = "x-score",
       parPaletteVc = c("royalblue", "red2", "green4"),
       parCexN=1.5,
       parLabVc = rep(c("*", "+", "x"), each=50)
  )
  ```
</details>


**Exercise:** OPLS is only available for binary classification so we remove one of the classes in the iris dataset. Remove the species versicolor and mutate the Species variable to remove the unused factor level by using e.g. `fct_drop` and save it to an object called `iris_2species`

<details>
  <summary>Solution</summary>
  
  
  ```R
  iris_2species <- iris %>%
    filter(Species != "versicolor") %>%
    mutate(Species = fct_drop(Species)) # this will drop the unused factor level "versicolor"
  ```
</details>

**Exercise:** Now perform the OPLS by doing the similar procedure as for PLS above. Now use the dataset `iris_2species` and add the arguments `orthoI = NA` and `predI=1` within the `opls` function

<details>
  <summary>Solution</summary>
  
  
  ```R
  opls_iris <- iris_2species %>%
    select(-Species) %>%
    opls(iris_2species$Species, orthoI = NA, predI=1)
  ```
</details>

**Exercise:** We customize the OPLS plot in a similar way as for the score plot above by setting `parPaletteVc = c("royalblue", "red2")` for the colors and `parLabVc = rep(c("*", "+"), each=50)` for the symbols within the plot call

<details>
  <summary>Solution</summary>
  
  
  ```R
  plot(opls_iris, 
       "group_var", 
       typeVc = "x-score",
       parPaletteVc = c("royalblue", "red2"),
       parLabVc = rep(c("*", "+"), each=50),
       parCexN=1.5
  )
  ```
</details>


_Developed by Björn Andersson and Jari Martikainen 2024_