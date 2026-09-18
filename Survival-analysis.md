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


E3: Fit an overall Kaplan-Meier curve for the entire cohort using the `survfit()` function with the formula `Surv(time, status) ~ 1`. Inspect the output using `summary()` to find the overall median survival time.

<details>
  <summary>Solution</summary>
  
  

```R
km_fit_all <- survfit(Surv(time, status) ~ 1, data = lung_clean)
summary(km_fit_all)
```
</details>


E4: Now fit Kaplan-Meier curves stratified by sex using survfit(Surv(time, status) ~ sex, data = lung_clean). Visualize the survival curves using ggsurvplot() from the survminer package.

<details>
  <summary>Solution</summary>
  
  

```R
km_fit_sex <- survfit(Surv(time, status) ~ sex, data = lung_clean)

ggsurvplot(
  km_fit_sex,
  data = lung_clean
)
```
</details>



E5: Improve the Kaplan-Meier plot by adding 95% confidence intervals (`conf.int = TRUE`), a number-at-risk table (`risk.table = TRUE`), the log-rank test p-value (`pval = TRUE`), and horizontal/vertical reference lines for median survival (`surv.median.line = "hv"`).

<details>
  <summary>Solution</summary>
  
  

```R
ggsurvplot(
  km_fit_sex,
  data = lung_clean,
  conf.int = TRUE,
  pval = TRUE,
  risk.table = TRUE,
  surv.median.line = "hv",
  palette = c("steelblue3", "firebrick3"),
  ggtheme = theme_classic()
)
```
</details>


E6: Run a formal log-rank test using `survdiff()` to test whether there is a statistically significant difference in survival between males and females. Is there a significant difference?

<details>
  <summary>Solution</summary>
  
  

```R
log_rank_res <- survdiff(Surv(time, status) ~ sex, data = lung_clean)
print(log_rank_res)


# Yes, p = 0.001
```
</details>


E7: The log-rank test is non-parametric and does not adjust for potential confounders. Fit a Cox proportional hazards regression model using `coxph()` to estimate the hazard ratio (HR) for sex adjusted for patient age. Inspect the coefficients and hazard ratios using `summary()`. What is the p-value for the variable sex?

<details>
  <summary>Solution</summary>
  
  

```R
cox_model <- coxph(Surv(time, status) ~ sex + age, data = lung_clean)
summary(cox_model)

# The p-value is 0.00218
```
</details>


E8: Use the function `tbl_regression` from the `gtsummary` package to receive a more cleaner output than from the summary function. Start by installing the `gtsummary` package by using the command `install.packages("gtsummary")` and thereafter apply the `tbl_regression` function to the `cox_model` object with the argument `exponentiate=TRUE` to get the output as a hazard ratio (HR) instead of log(HR).

<details>
  <summary>Solution</summary>
  
  

```R
install.packages("gtsummary")
cox_model %>% tbl_regression(exponentiate=TRUE)
```
</details>


E9: Test the proportional hazards assumption using the `cox.zph()` function, and plot the scaled Schoenfeld residuals over time using `ggcoxzph()` to assess whether hazard ratios remain constant over time.

<details>
  <summary>Solution</summary>
  
  

```R
ph_test <- cox.zph(cox_model)
print(ph_test)

ggcoxzph(ph_test)
```
</details>
