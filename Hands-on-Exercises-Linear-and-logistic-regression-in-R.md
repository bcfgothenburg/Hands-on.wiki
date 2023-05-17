Hands on Exercises Linear and logistic regression in R
================
## Background
Linear and logistic regression are used to describe data and to explain the relationship between the indpendent and dependent variables.
In linear regression, the dependent variable is continuous (i.e. height and weight) while in logistic regression the dependent variable is binary (i.e. yes/no, case/control, male/female).

## Background - Linear regression
Linear regression uses the ordinary least squares method (OLS) to determine the "best" straight line that describes the linear relationship between the dependent and independent variable

Y = a + bX

where Y is the dependent variable, a is intercept, b is the slope and X is the independent variable.

### Model performance
[Pearson coefficient](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient), or Pearson's $r$, measures the strength and direction of a linear relationship between two variables. The [R-squared value](https://en.wikipedia.org/wiki/Coefficient_of_determination), denoted by $R^2$, is the square of the correlation. It measures the proportion of variation in the dependent variable that can be attributed to the independent variable.


<p align="center">
    <img src="https://github.com/bcfgothenburg/Hands-on/blob/master/scatter_plot.png">
</p>

The regression coefficient $b$ can now have different signs, which can be interpreted as follows:

* $b > 0$:  positive correlation between x and y (as x increases, y increases)
* $b < 0$:  negative correlation between x and y (as x increases, y decreases)
* $b = 0$:  no correlation between x and y

## Tidy data
Tidy data makes data manipulation, modelling and visualization easier.
Tidying your data means storing it in a consistent form. When your data is tidy, each variable is a column, and each row is an observation. 
Once you have tidy data, a common first step is to transform it. 
Transformation includes narrowing in on observations of interest (data from a certain year, all cars with a certain color), 
creating new columns that are functions of existing columns (like computing BMI from height and weight), and calculating summary statistics (like counts or means). Together, tidying and transforming are called wrangling.


## dplyr basics
Pipe operator `%>%`, passes object on left hand side right hand side `%>%` 

"Piping" with `%>%` makes code more readable, e.g.
```R
iris %>%
  group_by(Species) %>%
  summarise(mean_sw = mean(Sepal.Width)) %>%
  arrange(mean_sw)
```
This can be interpreted as use dataset `iris`, group it on `Species`, use the `summarise` function to calculate the mean `Sepal.Width` (column `mean_sw`) and arrange/sort it on the new column `mean_sw`. 

## dplyr verbs

`mutate()` adds new columns that are functions of existing columns.

`select()` keep columns based on their names.

`filter()` keep rows matching a condition.

`summarise()` reduces multiple values down to a single summary.

`arrange()` changes the ordering of the rows.

Other frequently used: `rename()`, `distinct()`, `drop_na()`, `left_join()` etc.


These all combine naturally with `group_by()` which allows you to perform any operation "by group".
If you need help just use the help function or simply `?`, for example `?mutate`. By scrolling down to the examples for the functions you have a good way to learn how to use the functions.

So lets start the first data wrangling with tidyverse excersise!
Good Luck\!

## Tidyverse: get started
First install and load the `tidyverse` package if you haven't yet.
```{R}
# install.packages("tidyverse")
library(tidyverse)
```

### Exercises
**E1.** Get to know the data in the built in dataset `mtcars` by using the following code
```{r}
?mtcars
head(mtcars)
summary(mtcars)
```
**E2.** Use the `filter` function to select all cars with 6 cylinders (column `cyl`) in the dataset `mtcars`. HINT: use `?filter` to see an example.
<details>
  <summary>Solution E2</summary>
  
  
  ```R
  mtcars %>% filter(cyl == 6)
  ```
</details>


**E3.** Use the `filter` function to select all cars with 6 cylinders (column `cyl`) that can drive more than 20 miles per gallon (column `mpg`) in the dataset `mtcars`.
<details>
  <summary>Solution E3</summary>
  
  
  ```R
  mtcars %>% filter(cyl == 6, mpg > 20)
  ```
</details>

**E4.** Use the `select` function to select column `cyl` and `gear` in the dataset `mtcars`. HINT: use `?select` to see an example.

<details>
  <summary>Solution E4</summary>
  
  
  ```R
  mtcars %>% select(cyl, gear)
  ```
</details>

**E5.** Use the `select` function to select the first five columns and the last column in the dataset `mtcars`. HINT: use the `names` function to display the column names and thereafter use `:` within the select function to select the five first columns. Example: `select(first_column_name:fifth_column_name, last_column_name)`
<details>
  <summary>Solution E5</summary>
  
  
  ```R
  names(mtcars)
  mtcars %>% select(mpg:drat, carb)
  ```
</details>

**E6.** One mpg corresponds to 23.52 liters per 10 km. Use the `mutate` function to transform `mpg` to a new column called `liter_per_10km` by dividing 23.52 with `mpg` in the dataset `mtcars`. HINT: use `?mutate` to see an example.
<details>
  <summary>Solution E6</summary>
  
  
  ```R
  mtcars %>% 
    mutate(liter_per_10km = 23.52/mpg)
  ```
</details>

**E7.** Use the following code to recode the numeric column am to a factor column called am_recoded where  0 = Automatic, 1 = Manual.

```R
mtcars %>% mutate(am_recoded = recode(am, "0" = "Automatic", "1" = "Manual"))
```

Now extract the newly created column `am_recoded` using `select` or `pull` and pipe it to `table` function to get a table displaying the number of cars that are automatic and manual
<details>
  <summary>Solution E7</summary>
  
  
  ```R
  mtcars %>% 
    mutate(am_recoded = recode(mtcars$am, "0" = "Automatic", "1" = "Manual")) %>% 
    select(am_recoded) %>% 
    table
  ```
</details>

**E8.** Use the `group_by` and `summarise` functions to calculate the mean horsepower (column `hp`) grouped by number of cylinders (column `cyl`) in the dataset `mtcars`. HINT: use `?group_by` and `?summarise` to see examples. And finally sort the data using `arrange(desc(mean_hp))`
<details>
  <summary>Solution E8</summary>
  
  
  ```R
  mtcars %>% 
    group_by(cyl) %>% 
    summarise(mean_hp = mean(hp)) %>%
    arrange(desc(mean_hp))
  ```
</details>


**E9.** Combine what you have learned so far: Use the `mutate` function to create a new column called liter_per_10km (as above) which is the ratio of 23.52 and `mpg` in the dataset `mtcars`.
Use the `group_by` and `summarise` functions to calculate the mean and max fuel consumption liter_per_10km grouped by number of cylinders (column `cyl`). What do you have left?
<details>
  <summary>Solution E9</summary>
  
  
  ```R
  mtcars %>%
    mutate(liter_per_10km = 23.52/mpg) %>% 
    group_by(cyl) %>%
    summarise(mean_liter_per_10km = mean(liter_per_10km),
              max_liter_per_10km = max(liter_per_10km))

  ```
</details>


**E10.** Remove duplicated rows in your dataset using the `distinct` function
First create duplicated sample data by running `test_data <- bind_rows(mtcars, mtcars)` which binds two identical datasets together.
Check number if rows in the data frame by using the command `nrow` and remove the duplicated rows by using the `distinct` function and use `nrow` again to check it worked. HINT: use `?distinct` to see an example. 

<details>
  <summary>Solution E10</summary>
  
  
  ```R
  test_data <- bind_rows(mtcars, mtcars)
  nrow(test_data)
  test_data <- test_data %>% distinct
  nrow(test_data)
  ```
</details>

**E11.** Basic imputation: first create some sample data with some missing values.
```R
df <- data.frame(A = c(2,NA,9,NA),                 
                 B = c(4,NA,55,66),                 
                 C = c(3,44,1,NA))
```
We are going to replace all NAs in column A with the median for column A using `mutate` and `replace` functions. This can be done using the following code, where you should replace the three dots with the correct column name.
```R
df %>% mutate(... = replace(..., is.na(...), median(..., na.rm = TRUE)))
```

To do this for all columns use `mutate` and the `across` function. This can be done using the following code, where you should replace the three dots with the correct column names.
```R
df %>% mutate(across(..., ~replace(., is.na(.), median(., na.rm=TRUE))))
```

<details>
  <summary>Solution E11</summary>
  
  
  ```R
  df %>% mutate(A = replace(A, is.na(A), median(A, na.rm = TRUE)))
  df %>% mutate(across(A:C, ~replace(., is.na(.), median(., na.rm=TRUE))))
  ```
</details>

_Developed by Björn Andersson and Jari Martikainen 2023_