# Hands on Exercises Survival analysis

Survival analysis is used to analyze time-to-event data, such as time until death or disease recurrence among others. The key characteristic of survival data is censoring, which occurs when we do not observe the event of interest for some individuals during the study period.

## Packages

First we install and load all the required packages:

```R
# Install packages if not already installed
install.packages("tidyverse")
install.packages("survival")
install.packages("survminer")
```

We will use the `lung` dataset from the `survival` package, which contains data from 228 patients with advanced lung cancer:

* time: Survival time in days.
* status: Patient status (1 = censored, 2 = dead).
* sex: Sex (1 = Male, 2 = Female).
* age: Age in years.


## Exercises
E1: First, explore the dataset using `head()`. Then recode status into a standard binary indicator where 1 represents the event (death) and 0 represents censored observations. Also convert sex into a factor with labels "Male" and "Female". Save the cleaned dataset as `lung_clean`. Note that in this sample dataset we know that the status variable only consists of ones and twos.

<details>
  <summary>Solution</summary>
  
  

```R
head(lung)

lung_clean <- lung %>%
  mutate(
    status = if_else(status == 2, 1, 0),
    sex = factor(sex, levels = c(1, 2), labels = c("Male", "Female"))
  )
```
</details>


E2: Create a survival object using the `Surv()` function. Specify time and the recoded binary event variable `status`. Print the first few entries to observe how censored observations are marked with a `+`.

<details>
  <summary>Solution</summary>
  
  

```R
surv_obj <- Surv(time = lung_clean$time, event = lung_clean$status)
head(surv_obj)
```
</details>


E3: Fit an overall Kaplan-Meier curve for the entire cohort using the `survfit()` function with the formula `Surv(time, status) ~ 1`. Inspect the output using `summary()` to find the overall median survival time. **HINT**: Usually you can type `?name_of_the_function` to get a function description and examples. The `survfit` function can be used to generate survival curves for both Kaplan-Meier and Cox model. For further details and an example on how to use the `survit` function for Kaplan-Meier see the documentation for the appropriate method, i.e., `?survfit.formula`.

<details>
  <summary>Solution</summary>
  
  

```R
km_fit_all <- survfit(Surv(time, status) ~ 1, data = lung_clean)
summary(km_fit_all)

# The overall median survival time is between 306 and 310 days.
```
</details>

E4: The standard way is to present a Kaplan-Meier plot. This can be done using the function `ggsurvplot`, from the package `survminer`, on the `km_fit_all` object from the above exercise. To also show the median survival time include the argument `surv.median.line = "hv"` in the function call.

<details>
  <summary>Solution</summary>
  
  

```R
ggsurvplot(km_fit_all, surv.median.line = "hv")
```
</details>

E5: Now fit Kaplan-Meier curves stratified by sex using survfit(Surv(time, status) ~ sex, data = lung_clean). Using the same argument as above (`surv.median.line = "hv"`) you will now see median survival time for each group.

<details>
  <summary>Solution</summary>
  
  

```R
km_fit_sex <- survfit(Surv(time, status) ~ sex, data = lung_clean)

ggsurvplot(km_fit_sex, surv.median.line = "hv")
```
</details>



E6: Improve the Kaplan-Meier plot by adding 95% confidence intervals (`conf.int = TRUE`), a number-at-risk table (`risk.table = TRUE`), the log-rank test p-value (`pval = TRUE`) and set group colors (`palette = c("steelblue3", "firebrick3")`).

<details>
  <summary>Solution</summary>
  
  

```R
ggsurvplot(
  km_fit_sex,
  surv.median.line = "hv",
  conf.int = TRUE,
  risk.table = TRUE,
  pval = TRUE,
  palette = c("steelblue3", "firebrick3")
)
```
</details>


E7: Run a formal log-rank test using `survdiff()` to test whether there is a statistically significant difference in survival between males and females. Is there a significant difference? **HINT:** The formula for `survdiff` is identical to `survfit` formula in E5, in other words replace `survfit` with `survdiff`.

<details>
  <summary>Solution</summary>
  
  

```R
survdiff(Surv(time, status) ~ sex, data = lung_clean)

# Yes, p = 0.001
```
</details>


E8: The log-rank test is non-parametric and does not adjust for potential confounders. Fit a Cox proportional hazards regression model using `coxph()` to estimate the hazard ratio (HR) for sex adjusted for patient age and save it to an object called `cox_model`. Inspect the coefficients and hazard ratios using `summary()`. What is the hazard ratio and p-value for the variable sex? **HINT:** Note that also `coxph` is very similar to the `survfit` function. When adjusting for age include `+ age` in the formula.

<details>
  <summary>Solution</summary>
  
  

```R
cox_model <- coxph(Surv(time, status) ~ sex + age, data = lung_clean)
summary(cox_model)

# The hazard ratio for sex is in the column exp(coef) and equals 0.598566 and the p-value is 0.00218
# A hazard ratio below 1 corresponds to a decrease in risk. 
# HR = 0.6 <=> 40% decrease in risk for Females when compared to Males.
```
</details>


E9: Use the function `tbl_regression` from the `gtsummary` package to receive a cleaner and a more publication-ready output than from the `summary` function. Start by installing the `gtsummary` package by using the command `install.packages("gtsummary")` and thereafter apply the `tbl_regression` function to the `cox_model` object with the argument `exponentiate=TRUE` to get the output as a hazard ratio (HR) instead of log(HR).

<details>
  <summary>Solution</summary>
  
  

```R
install.packages("gtsummary")
cox_model %>% tbl_regression(exponentiate=TRUE)
```
</details>


E10: Test the proportional hazards assumption using the `cox.zph()` function, and plot the scaled Schoenfeld residuals over time using `ggcoxzph()` to assess whether hazard ratios remain constant over time.

<details>
  <summary>Solution</summary>
  
  

```R
ph_test <- cox.zph(cox_model)
ggcoxzph(ph_test)

# p > 0.05 so the proportional hazards assumption hold (are not violated)
```
</details>
