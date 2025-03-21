Hands on Exercises Volcano plots from scratch using ggplot2
================
## Packages

First we install and load all the required packages:

```{R}
# tidyverse
install.packages("tidyverse")

library(tidyverse)
```
A volcano plot is a type of scatter plot that is particularly useful for visualizing the results of statistical tests, especially in fields like genomics and proteomics. It displays the relationship between statistical significance (p-value) and the magnitude of change (log2 fold change) between two groups. Essentially,  it enables quick identification of biomarkers that are both highly significant and show a large effect. The x-axis typically represents the magnitude of change (log2 fold change) and the y-axis represents the statistical significance (-log10 p-value). Log2 transformation of fold change assigns negative values to down-regulated biomarkers and positive values to up-regulated biomarkers. Conversely, -log10 transformation of p-values inverts their scale, making low p-values high and high p-values low.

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

**Exercise:** The data is in wide format (_id, treatment, time_0, time_1, time_4, time_6_) and we will transform it to long format (_id, treatment, name, value_) by piping `lead` to the function `pivot_longer` with the argument `cols = time_0:time_6` which specifies that the columns _time_0_ to _time_6_ are to be pivoted into longer format. Save the transformed data in the object `lead_long`. Click [here](https://tidyr.tidyverse.org/reference/pivot_longer.html#ref-examples) to see an example of `pivot_longer` in action. The Example sections in R help files are often very helpful.

<details>
  <summary>Solution</summary>
  
  
  ```R
  lead_long <- lead %>%
    pivot_longer(cols = time_0:time_6)
  ```
</details>

**Exercise:** Have a look at the `lead_long` object with the `head()` function. 

<details>
  <summary>Solution</summary>
  
  
  ```R
  head(lead_long)

  # Each blood lead level measurement (value) has now one row per id and timepoint.
  ```
</details>

**Exercise:** Create a new column named `time` in `lead_long` by applying `parse_number` on the `name` column to extract the numerical value from the values in the `name` column and save it to the object `lead_long`. Double check with the `head()` function that it worked.

<details>
  <summary>Solution</summary>
  
  
  ```R
  lead_long <- lead_long %>%
    mutate(time = parse_number(name))

  head(lead_long)
  ```
</details>

**Exercise:** Now that we have the data in long format we are ready to create some plots. Start by plotting individual trajectories of the data. Pipe `lead_long` to `ggplot` with `aes(time, value, group = id, col = treatment`)` and add the layer geom_line()

<details>
  <summary>Solution</summary>
  
  
  ```R
  lead_long %>%
    ggplot(aes(time, value, group = id, col = treatment)) +
    geom_line() +
    scale_color_manual(values = c("firebrick3", "dodgerblue")) +  # set colors manually
    scale_x_continuous(breaks = c(0, 1, 4, 6)) +  # set breaks on the x-axis to the actual time points
    theme_classic()  # cleaner plot with white background

    # variations of the three last layers will be added to all coming plots without further explanations
  ```
</details>

**Exercise:** Plot the individual trajectories split by treatment group by adding the layer `facet_wrap(vars(treatment))` to the previous code

<details>
  <summary>Solution</summary>
  
  
  ```R
  lead_long %>%
    ggplot(aes(time, value, group = id, col = treatment)) +
    geom_line() +
    scale_color_manual(values = c("firebrick3", "dodgerblue")) +
    scale_x_continuous(breaks = c(0, 1, 4, 6)) +
    theme_classic() +
    facet_wrap(vars(treatment))
  ```
</details>

**Exercise:** Plot the individual trajectories split by id but since there are 100 samples we can narrow down the data to the first 20 samples by piping the `lead_long` to `filter(id %in% 1:20)` before we pipe it further to `ggplot` followed by adding the layer `facet_wrap(vars(id))`

<details>
  <summary>Solution</summary>
  
  
  ```R
  lead_long %>%
    filter(id %in% 1:20) %>%
    ggplot(aes(time, value, group = id, col = treatment)) +
    geom_line() +
    scale_x_continuous(breaks = c(0, 1, 4, 6)) +
    scale_color_manual(values = c("firebrick3", "dodgerblue")) +
    theme_classic() +
    facet_wrap(vars(id))
  ```
</details>

**Exercise:** Plotting means and error bars for each timepoint is a very informative plot. Recreate the Figure 1 that is in the article by piping `lead_long` to `ggplot` with `aes(time, value, col = treatment)` followed by adding the layers

```R
stat_summary(aes(group = treatment), geom = "point", fun = mean, size = 1.8, position = position_dodge(width = 0.2)) +
stat_summary(aes(group = treatment), geom = "errorbar", fun.data = mean_se, position = position_dodge(width = 0.2), width = 0.2) +
stat_summary(aes(group = treatment), geom = "line", fun = mean, position = position_dodge(width = 0.2))
```

<details>
  <summary>Solution</summary>
  
  
  ```R
  lead_long %>%
    ggplot(aes(time, value, col = treatment)) +
    stat_summary(aes(group = treatment), geom = "point", fun = mean, size = 1.8, position = position_dodge(width = 0.2)) +
    stat_summary(aes(group = treatment), geom = "errorbar", fun.data = mean_se, position = position_dodge(width = 0.2), width = 0.2) +
    stat_summary(aes(group = treatment), geom = "line", fun = mean, position = position_dodge(width = 0.2)) +
    scale_x_continuous(breaks = c(0, 1, 4, 6)) +
    scale_color_manual(values = c("firebrick3", "dodgerblue")) +
    theme_classic()
  ```
</details>

**Exercise:** Try setting the width to 0 in the errorbar layer and have a look if you prefer that the whiskers have no width. Removing the width can sometimes make the plot look cleaner.

<details>
  <summary>Solution</summary>
  
  
  ```R
    lead_long %>%
      ggplot(aes(time, value, col = treatment)) +
      stat_summary(aes(group = treatment), geom = "point", fun = mean, size = 1.8, position = position_dodge(width = 0.2)) +
      stat_summary(aes(group = treatment), geom = "errorbar", fun.data = mean_se, position = position_dodge(width = 0.2), width = 0) +
      stat_summary(aes(group = treatment), geom = "line", fun = mean, position = position_dodge(width = 0.2)) +
      scale_x_continuous(breaks = c(0, 1, 4, 6)) +
      scale_color_manual(values = c("firebrick3", "dodgerblue")) +
      theme_classic()
  ```
</details>

**Exercise:** Create a boxplot of the data at the timepoints by piping `lead_long` to `ggplot` with `aes(factor(time), value, fill = treatment)` and add the layer `geom_boxplot(width = 0.4)`

<details>
  <summary>Solution</summary>
  
  
  ```R
  lead_long %>%
    ggplot(aes(factor(time), value, fill = treatment)) +
    geom_boxplot(width = 0.4) +
    scale_fill_manual(values = c("firebrick3", "dodgerblue")) +
    theme_classic()
  ```
</details>

**Exercise:** Create a boxplot with jittered data points over the box plots by replacing the `geom_boxplot()`-layer from the previous code with 

```R
geom_boxplot(width = 0.4, position = position_dodge(width = 0.5), outliers = FALSE)
```

and by adding the layer

```R
geom_point(pch = 21, position = position_jitterdodge(jitter.width = 0.2, dodge.width = 0.5))
```

<details>
  <summary>Solution</summary>
  
  
  ```R
  lead_long %>%
    ggplot(aes(factor(time), value, fill = treatment)) +
    geom_boxplot(width = 0.4, position = position_dodge(width = 0.5), outliers = FALSE) +
    geom_point(pch = 21, position = position_jitterdodge(jitter.width = 0.2, dodge.width = 0.5)) +
    scale_fill_manual(values = c("firebrick3", "dodgerblue")) +
    theme_classic()
  ```
</details>

**Exercise:** Create a violin plot overlayed with a boxplot by adding only the following layers after the ggplot-line from the previous code

```R
geom_violin(position = position_dodge(width = 0.9)) +
geom_boxplot(width = 0.2, position = position_dodge(width = 0.9))
```

<details>
  <summary>Solution</summary>
  
  
  ```R
  lead_long %>%
    ggplot(aes(factor(time), value, fill = treatment)) +
    geom_violin(position = position_dodge(width = 0.9)) +
    geom_boxplot(width = 0.2, position = position_dodge(width = 0.9)) +
    scale_fill_manual(values = c("firebrick3", "dodgerblue")) +
    theme_classic()
  ```
</details>

**Exercise:** As a last step compute the mean and sd for each treatmeant group at each timepoint by piping `lead_long` to `group_by(treatment, time)` followed by piping it further to `summarise(mean = mean(value), sd = sd(value))`

<details>
  <summary>Solution</summary>
  
  
  ```R
  lead_long %>%
    group_by(treatment, time) %>%
    summarise(mean = mean(value), sd = sd(value))
  ```
</details>


_Developed by Björn Andersson and Jari Martikainen 2024_