Hands on Exercises Plotting data distribution using R
================
## Background
An important part of any data analysis is to perform exploratory data analysis (EDA). One of these steps is to check the distribution of data.
A lot of statistical tests assume normality therefore it is of importance to know how the check if the data fulfills the assumption of normality. We will demonstrate how to produce:

- Histograms
- Density plots
- Bar plots
- Box plots
- violin plots
- qqplot and the shapiro test


## Histogram
### Check the distribution using histogram using ggplot2

We will start by simulating normally distributed data with mean 80 and standard deviation 10
```R
norm_data <- rnorm(n=1000, mean=80, sd=10)
```

ggplot requires the input as a data frame, therefore we create data frame with a column called `norm_data` before we pipe it to ggplot which generates the classical bell shaped distribution

```R
data.frame(norm_data=norm_data) %>%
 ggplot(aes(norm_data)) +
 geom_histogram()
```

<p align="center">
    <img src="https://github.com/bcfgothenburg/Hands-on/blob/master/norm_data.png">
</p>


## Before you start
First install and load the `tidyverse` package if you haven't yet.
```{R}
# install.packages("tidyverse")
library(tidyverse)
```

### Exercises
**E1.** Download the demo data using the following line of code
```{r}
df_in <- read.table("https://raw.githubusercontent.com/bcfgothenburg/Hands-on/master/distribution_demo.txt",
                    header = TRUE, 
                    stringsAsFactors = TRUE)

```
**E2.** Have a look at the data using `head()` and `summary()` on the object `df_in`


<details>
  <summary>Solution E2</summary>
  
  
  ```R
head(df_in)
summary(df_in)
  ```
</details>


**E3.** We start with creating a basic histogram of the height column for the total population from the object `df_in`. To do this, we use `ggplot` function with `aes(Height)` and the layer `geom_histogram()`. Hint: Type `?geom_histogram` in the console for an example.
<details>
  <summary>Solution E3</summary>
  
  
  ```R
  df_in %>%
   ggplot(aes(Height)) +
   geom_histogram()
  ```
</details>

**E4.** To make the histogram look nicer add the layers `ggtitle("Total population")` and `theme_classic()`

<details>
  <summary>Solution E4</summary>
  
  
  ```R
  df_in %>%
   ggplot(aes(Height)) +
   geom_histogram() +
   ggtitle("Total population") +
   theme_classic()
  ```
</details>

**E5.** Now we will create grouped histograms by the column Sex. To achieve this add `group=Sex, fill=Sex` within the `aes()` to the code above. Note that the total population is still shown but now colored by the column `Sex` but if you specify position="identity" within `geom_histogram()` you will have separate histograms for the column `Sex`. To better visualize the groups add `alpha=0.5` to geom_histogram(), this will make the histograms transparently overlay eachother.

<details>
  <summary>Solution E5</summary>
  
  
  ```R
  df_in %>%
   ggplot(aes(Height, group=Sex, fill=Sex)) +
   geom_histogram(alpha=0.5, position="identity") +
   theme_classic()
  ```
</details>

**E6.** Now we will use a bar plot to look at the distribution of the discrete variable `training_week`. We will use `geom_bar()` instead of geom_histogram(). Note that ggplot by default creates a stacked bar plot.
<details>
  <summary>Solution E6</summary>
  
  
  ```R
df_in %>%
  ggplot(aes(training_week, group=Sex, fill=Sex)) +
  geom_bar() +
  theme_classic()
  ```
</details>

**E7.** To easier visualize the differences between the groups we will now create an unstacked bar plot by adding `position="dodge2"` in the 
 `geom_bar()` layer. We will also add `width=0.4` to make the bars thinner.

```R
ddata %>%
  mutate(training_week = as.factor(training_week)) %>%
  ggplot(aes(training_week, group=Sex, fill=Sex)) +
  geom_bar(position="dodge2", width=0.4) +
  theme_classic() +
  scale_y_continuous(expand = expansion(mult = c(0.00, 0.1)))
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