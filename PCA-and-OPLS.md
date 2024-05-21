Hands on Exercises PCA and OPLS
================
## Packages

First we install all the required packages:

```{R}
# tidyverse
install.packages("tidyverse")

# ggfortify
install.packages("ggfortify")

# ropls
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("ropls") 
```

We will use the built in dataset `iris` that contains the measurements in centimeters of the variables _sepal length_ and _width_ and _petal length_ and _width_, respectively, for 50 flowers from each of 3 species of iris. The species are _setosa_, _versicolor_ and _virginica_.


### Exercises
**E1.** Get to know the data by using `head()`, `str()` and `help()` on the builtin dataset `iris`

<details>
  <summary>Solution</summary>
  
  
  ```R
  head(iris)
  str(iris)
  help(iris)
  ```
</details>


_Developed by Björn Andersson and Jari Martikainen 2024_