Hands on Exercises Publication‐ready summary‐ and result tables
================
## Packages

First we install and load all the required packages:

```{R}
install.packages("tidyverse")
install.packages("gtsummary")
install.packages("writexl")

library(tidyverse)
library(gtsummary)
library(writexl)
```

`gtsummary` is an R package that simplifies the creation of elegant and publication-ready summary and regression tables. It automates the calculation of descriptive statistics and allows for easy customization of table appearance, footnotes, and headers. The package works seamlessly with the tidyverse, making it a powerful tool for data analysis and reporting.
For these exercises, we will use the built-in trial dataset from the `gtsummary` package. This dataset contains demographic and clinical information for 200 patients.

## Creating publication-ready summary and result tables

### Exercises

**Exercise:** The first step is to get to know the data by using `head()` on the dataset `trial`

<details>
  <summary>Solution</summary>
  
  
  ```R
  head(trial)
  ```
</details>



**Exercise:** Create a summary table of the `trial` dataset by piping `trial` to the `tbl_summary` function


<details>
  <summary>Solution</summary>
  
  
  ```R
  trial %>% tbl_summary
  ```
</details>

**Exercise:** Create the same table but now split the data by the treatment variable trt. Use the by argument within the `tbl_summary` function call.

<details>
  <summary>Solution</summary>
  
  
  ```R
  trial %>% tbl_summary(by = trt)
  ```
</details>

**Exercise:** Create a table that only includes the variables age, stage, and marker. Use the include argument.

<details>
  <summary>Solution</summary>
  
  
  ```R
  trial %>% 
    tbl_summary(by = trt, include = c(age, stage, marker))
  ```
</details>


**Exercise:** From now on we skip the include argument and use the full data set. For the age variable, show the mean and standard deviation (sd) instead of the default which is median (Q3-Q1).
**Hint:** Use the statistic argument. Look at the help file for tbl_summary to see how to specify statistics for a single variable. Type `?tbl_summary` in the console.

<details>
  <summary>Solution</summary>
  
  
  ```R
  trial %>% 
    tbl_summary(
      by = trt, 
      statistic = list(age ~ "{mean} ({sd})")
    )

  ```
</details>

**Exercise:** Add a p-value by doing comparisons between groups by piping to the `add_p` function.

<details>
  <summary>Solution</summary>
  
  
  ```R
  trial %>% 
    tbl_summary(
      by = trt, 
      statistic = list(age ~ "{mean} ({sd})")
    ) %>%
    add_p

  ```
</details>


**Exercise:** By default the statistical test for continuous variables is the `wilcox.test`. Now change the statistical test for the variable `age` to a t-test. This can be done by using the `test` argument within the `add_p` function. You have to specify a list of all variables you want to change the statistical test for and which test that should be performed. **Hint:** `test = list(variable_name ~ "t.test")`

<details>
  <summary>Solution</summary>
  
  
  ```R
  trial %>% 
    tbl_summary(
      by = trt, 
      statistic = list(age ~ "{mean} ({sd})")
    ) %>%
    add_p(test = list(age ~ "t.test"))

  ```
</details>

**Exercise:** By default the statistical test for categorical variables is the `chisq.test`. Change the statistical for all categorical variables to the `fisher.test`. In the same list as above, add all_categorical() ~ "fisher.test".

<details>
  <summary>Solution</summary>
  
  
  ```R
  trial %>% 
    tbl_summary(
      by = trt, 
      statistic = list(age ~ "{mean} ({sd})")
    ) %>%
    add_p(test = list(age ~ "t.test", all_categorical() ~ "fisher.test"))

  ```
</details>

**Exercise:** Add the title "Table 1. Patient Demographics" to your table by using the `modify_caption` function. **Hint:** Type `?modify_caption` to see an example.

<details>
  <summary>Solution</summary>
  
  
  ```R
  trial %>% 
    tbl_summary(
      by = trt, 
      statistic = list(age ~ "{mean} ({sd})")
    ) %>%
    add_p(test = list(age ~ "t.test", all_categorical() ~ "fisher.test")) %>%
    modify_caption("**Table 1. Patient Demographics**")
   
   # note that the double stars in "**Table 1. Patient Demographics**" makes the title bold
  ```
</details>

**Exercise:** When using `gtsummary` to build a table with p-values, you'll often need to format them for presentation. Your task is to format the p-values so they are rounded to four decimal places. Use the `pvalue_fun` argument within the `add_p()` function. The input for this argument is a function that formats the p-values. Use the following function: `\(x) style_sigfig(x, 4)`. Note that you can also use `\(x) round(x, 4)` to achieve the same.

<details>
  <summary>Solution</summary>
  
  
  ```R
  trial %>% 
    tbl_summary(
        by = trt, 
        statistic = list(age ~ "{mean} ({sd})")
    ) %>%
    add_p(test = list(age ~ "t.test", all_categorical() ~ "fisher.test"), pvalue_fun = \(x) style_sigfig(x, 4)) %>%
    modify_caption("Table 1. Patient Demographics")

  # note that if you want the exact p-value you can use pvalue_fun = as.character
  ```
</details>

**Exercise:** To save the table in excel-format pipe the table to `as_tibble` followed by piping to `write_xlsx` and specify a filename withing the `write_xlsx` function call. If you don't specify a path the file is saved in your current working directory. Check the working directory with `getwd()` and use `setwd()` if you want to change working directory.

<details>
  <summary>Solution</summary>
  
  
  ```R
  trial %>% 
    tbl_summary(
        by = trt, 
        statistic = list(age ~ "{mean} ({sd})")
    ) %>%
    add_p(test = list(age ~ "t.test", all_categorical() ~ "fisher.test"), pvalue_fun = \(x) style_sigfig(x, 4)) %>%
    modify_caption("Table 1. Patient Demographics") %>%
    as_tibble %>%
    write_xlsx("Table1.xlsx")
  ```
</details>

**Exercise:** Create a table that summarises a linear regression model using the function `tbl_regression`. Start by specifying the linear regression model by using the `lm` function with marker as dependent variable and age as independent variables, thereafter pipe it to `tbl_regression`.


<details>
  <summary>Solution</summary>
  
  
  ```R
  lm(marker ~ age, data=trial) %>% tbl_regression()
  ```
</details>



_Developed by Björn Andersson and Jari Martikainen 2025_