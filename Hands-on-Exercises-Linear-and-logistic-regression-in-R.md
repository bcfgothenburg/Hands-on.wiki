Hands on Exercises Linear and logistic regression in R
================
## Background
Linear and logistic regression are used to describe data and to explain the relationship between the indpendent and dependent variables.
In linear regression, the dependent variable is continuous (i.e. height and weight) while in logistic regression the dependent variable is binary (i.e. yes/no, case/control, male/female).

## Background - Linear regression
Linear regression uses the ordinary least squares method (OLS) to determine the "best" straight line that describes the linear relationship between the dependent and independent variable

Y = a + bX

where $Y$ is the dependent variable, $a$ is intercept, $b$ is the slope and $X$ is the independent variable.

### Model performance
[Pearson coefficient](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient), or Pearson's $r$, measures the strength and direction of a linear relationship between two variables. The [R-squared value](https://en.wikipedia.org/wiki/Coefficient_of_determination), denoted by $R^2$, is the square of the correlation. It measures the proportion of variation in the dependent variable that can be attributed to the independent variable.


<p align="center">
    <img src="https://github.com/bcfgothenburg/Hands-on/blob/master/scatter_plot.png">
</p>

The regression coefficient $b$ can have different signs, which can be interpreted as follows:

* $b > 0$:  positive correlation between x and y (as x increases, y increases)
* $b < 0$:  negative correlation between x and y (as x increases, y decreases)
* $b = 0$:  no correlation between x and y


## Background - Logistic regression
[Logistic regression](https://en.wikipedia.org/wiki/Logistic_regression) estimates the effects of independent variables on an binary dependent variable (i.e. yes/no, case/control, male/female).
logOR = ax + b


In logistic regression, the odds ratio (OR) is used to interpret the association between the dependent and independent variables.

To interpret the odds ratio, the value of one indicates both conditions have equal odds. As the OR deviates from one in either direction, the association between the dependent and independent variable increases.

* OR = 1: There is no association
* OR > 1: There is an increased risk
* OR < 1: There is an decreased risk



## R regression basics
### Linear regression can be performed in R with the function `lm`:

The `lm` command takes the variables in the format:
```R
lm_model <- lm(dependent_variable ~ independent_variables, data = data_input)
```
With the command `summary(lm_model)` you can see detailed information on the model's performance and coefficients.


### Logistic regression can be performed in R with the function `glm` with the argument `family="binomial"`:

The `glm` command takes the variables in the format:
```R
glm_model <- glm(dependent_variable ~ independent_variables, data = data_input, family="binomial")
```
Note that we have to use `family="binomial"` when we have a binary dependent variable.

With the command `summary(glm_model)` you can see detailed information on the model's performance and coefficients.


## Before you start
First install and load the `tidyverse` and `broom` packages if you haven't yet.
```{R}
# install.packages("tidyverse")
# install.packages("broom")
library(tidyverse)
library(broom)
```

### Exercises
**E1.** Get to know the data in the built in dataset `mtcars` by using the following code
```{r}
?mtcars
head(mtcars)
summary(mtcars)
```
**E2.** Before you start with your linear regression analysis it is always a good idea to start with a simple plot(s) of the variables of interest. This part is called exploratory data analysis (EDA). Create a scatter plot for the variables `mpg` and `hp` in the dataset `mtcars`


<details>
  <summary>Solution E2</summary>
  
  
  ```R
  mtcars %>% 
ggplot(aes(hp, mpg)) + 
geom_point() +
theme_classic()
  ```
</details>


**E3.** In the scatter plot in E2 you could see that the more horse power a car has, the less miles per gallon the can travel. Now it is time to run a linear regression model using the `lm` function. Use `mpg` as dependent variable, `hp` as independent variable and use the dataset mtcars.
<details>
  <summary>Solution E3</summary>
  
  
  ```R
  lm(mpg ~ hp, data=mtcars)
  ```
</details>

**E4.** Store linear regression model from E3 to an object called `lm_fit` and use the `summary()` function on the `lm_fit` object 

<details>
  <summary>Solution E4</summary>
  
  
  ```R
  lm_fit <- lm(mpg ~ hp, data=mtcars)
  summary(lm_fit)
  ```
</details>

**E5.** The summary function outputs the summary of the analysis directly into the console which makes it difficult to further process the output. The `broom` package makes a modelers life easier as it contains functions to extract information from the summary of a model and returns it in standardised format (tibble) that you further can process or save. Load the package `broom` if you haven't and use three broom functions below on the `lm_fit` object:

* tidy(): constructs a tibble that summarizes the model’s statistical findings. This includes coefficients and p-values for each term in a regression, per-cluster information in clustering applications, or per-test information for multtest functions.
* augment(): add columns to the original data that was modeled. This includes predictions, residuals, and cluster assignments.
* glance(): construct a concise one-row summary of the model. This typically contains values such as R^2, adjusted R^2, and residual standard error that are computed once for the entire model.

<details>
  <summary>Solution E5</summary>
  
  
  ```R
  tidy(lm_fit)
  augment(lm_fit)
  glance(lm_fit)
  ```
</details>

**E6.** Let's add a regression line to the scatter plot in E1 using the ggplot layer `geom_smooth()` with `method="lm"`. By default this prints out the confidence interval and this can be disabled using the argument `se=FALSE`
<details>
  <summary>Solution E6</summary>
  
  
  ```R
    mtcars %>% 
ggplot(aes(hp, mpg)) + 
geom_point() +
geom_smooth(method="lm", se=FALSE) +
theme_classic()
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