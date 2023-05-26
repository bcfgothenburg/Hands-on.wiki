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


**E3.** In the scatter plot in E2 you could see that the more horse power a car has, the less miles per gallon it can travel. Now it is time to run a linear regression model using the `lm` function. Use fuel efficiency `mpg` as dependent variable, horsepower `hp` as independent variable and use the dataset mtcars.
<details>
  <summary>Solution E3</summary>
  
  
  ```R
  lm(mpg ~ hp, data=mtcars)
  ```
</details>

**E4.** Store linear regression model from E3 to an object called `lm_fit` and use the `summary()` function on the `lm_fit` object. What is the coefficient of hp? What does it mean?

<details>
  <summary>Solution E4</summary>
  
  
  ```R
  lm_fit <- lm(mpg ~ hp, data=mtcars)
  summary(lm_fit)
  # The coefficient is -0.06823. Every one unit increase in hp decreases the fuel efficiency with 0.06832 mpg.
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

**E7.** We will now perform a logistic regression. Start by installing the package `mlbench` and load the dataset `PimaIndiansDiabetes` using the following commands.

```R
install.packages("mlbench")
data("PimaIndiansDiabetes", package = "mlbench")
```


Start by having a look at the data using the `head` function. As previously shown in the Regression basics above, we use the `glm` command with the argument `family="binomial"` to perform a logistic regression. Use diabetes as the dependent variable and glucose as the independent variable from the dataset `PimaIndiansDiabetes`. Save the logistic regression model to an object named `glm_model`
<details>
  <summary>Solution E7</summary>
  
  
  ```R
glm_model <- glm(diabetes ~ glucose, data=PimaIndiansDiabetes, family="binomial")
  ```
</details>

**E8.** Is glucose significantly associated with diabetes? Use the `summary` function to display the glm_model output
<details>
  <summary>Solution E8</summary>
  
  
  ```R
  summary(glm_model)
  ```
</details>


**E9.** The output from the summary function is not that useful (the coeffiecients are log odds ratios which are hard to interpret) as you normally want to look at the odds ratio from the logistic regression. Use the `tidy` function on the glm_model together with the argument `exponentiate=TRUE` to make it display odds ratios instead of log odds ratios. Note: this can also be done using base R with `exp(coef(glm_model))` but this gives the output to the console and not in a data frame format
<details>
  <summary>Solution E9</summary>
  
  
  ```R
tidy(glm_model, exponentiate=TRUE)

  ```
</details>


**E10.** What is the odds ratio of glucose in the model? What does it mean?

<details>
  <summary>Solution E10</summary>
  
  
  ```R
  The odds ratio is 1.04 which means that for every one unit increase in glucose the risk of diabetes increases with 4%.
  ```
</details>

**E11.** Finally, compute the confidence intervals for the glm model. The tidy function is very useful as it can return confidence intervals by adding the argument `conf.int=TRUE`. Combine it with the argument `exponentiate=TRUE` to get confidence intervals for the odds ratios.

<details>
  <summary>Solution E11</summary>
  
  
  ```R
tidy(glm_model, exponentiate=TRUE, conf.int=TRUE)
  ```
</details>

**E12.** Use the following code to predict the probability of being either diabetes-positive and diabetes-negative. 

```R
prob <- predict(glm_model, type = "response")
```

Use the following code to categorize individuals into the two groups "pos" and "neg" based on their predicted probabilities.

```R
pred.class <- if_else(prob > 0.5, "pos", "neg")
```

A confusion matrix is a cross tabulation of predicted classes versus observed classes from which accuracy, sensitivty, specificity etc can be computed. Use the `table` function with `predicted=pred.class` and `observed=PimaIndiansDiabetes$diabetes` to create the confusion matrix. How many has been correctly classified as having diabetes?

<details>
  <summary>Solution E12</summary>

  ```R
table(predicted=pred.class, observed=PimaIndiansDiabetes$diabetes)
# 130 is correctly classified as having diabetes
  ```
</details>

**E13** You can get a lot of useful information about the performance of the model using the function `confusionMatrix` from the R package `caret`. Install the package using `install.packages("caret")` and load it. Now use the function `confusionMatrix` with the first argument  `factor(pred.class)` and second argument the observed classes `PimaIndiansDiabetes$diabetes`.

<details>
  <summary>Solution E13</summary>

  ```R
install.packages("caret")
library(caret)
confusionMatrix(factor(pred.class), PimaIndiansDiabetes$diabetes)
  ```
</details>


**E14** A common way to visualize the performance of a binary classifier is the Receiver Operating Characteristic curve (ROC curve). There is a lot of ways to do it in R. One easy way is to use the `roc` function from the `pROC` package. The `roc` functions takes as input the observed classes (PimaIndiansDiabetes$diabetes) and the predicted probabilities (prob). Install the package `pROC` and load it. Run the following code:

  ```R
install.packages("pROC")
library(pROC)
roc(response = PimaIndiansDiabetes$diabetes,
    predictor = prob, 
    plot = TRUE, 
    legacy.axes = TRUE, 
    percent = TRUE,
    main = 'ROC curve',
    xlab = 'False Positive Percentage (1 - Specificity)',
    ylab = 'True Positive Percentage (Sensitivity)',
    print.auc = TRUE,
    print.auc.x = 100, 
    print.auc.y = 100, 
    col = 'firebrick', 
    lwd = 3)
  ```

What is the AUC?

<details>
  <summary>Solution E14</summary>

  ```R
# The AUC is 78.8%
  ```
</details>

As a final note: by now you should be familiarised with simple linear and logistic regression models in R. The same workflow is applied when you add more independent variables to your models and run multivariable regression.

_Developed by Björn Andersson and Jari Martikainen 2023_