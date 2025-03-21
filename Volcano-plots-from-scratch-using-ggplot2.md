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

We will use an example proteomics dataset consisting of 3 controls and 3 samples exposed for hypoxia. It contains 2865 rows which corresponds to 2865 proteins. P-values and log2FC are already present in the data. Log2FC is calculated as Hypoxia vs Control.

## Visualization of volcano plot

You can download the data from [here](https://raw.githubusercontent.com/bcfgothenburg/Hands-on/refs/heads/master/Proteomics_volcano_ex.txt) and read it from the disk if you want but we will skip that part and read it directly from the web using the function `read_tsv`

``` r
df_in <- read_tsv("https://raw.githubusercontent.com/bcfgothenburg/Hands-on/refs/heads/master/Proteomics_volcano_ex.txt")
```

### Exercises

**Exercise:** The first step is to get to know the data by using `head()` on the dataset `df_in`

<details>
  <summary>Solution</summary>
  
  
  ```R
  head(df_in)
  ```
</details>

**Exercise:** The foundation of a volcano plot is a scatter plot. Start by plotting `log2FC` on the x-axis and `Pvalue` on the y-axis using ggplot.

<details>
  <summary>Solution</summary>
  
  
  ```R
  df_in %>%
    ggplot(aes(Log2fc_Hypoxia_vs_Control, Pvalue)) +
    geom_point()
  ```
</details>

**Exercise:** Have a look at the figure produced in the previous exercise. Note that now the range of the y-axis is from 0 to 1, which causes the most significant proteins to stack on top of each other near 0. This is easily fixed by applying a -log10 transformation to the p-values. The -log10 transformation converts small p-values into large, positive values. This visually emphasizes the most statistically significant findings, making them stand out in the plot.

<details>
  <summary>Solution</summary>
  
  
  ```R
  df_in %>%
    ggplot(aes(Log2fc_Hypoxia_vs_Control, -log10(Pvalue))) +
    geom_point()
  ```
</details>

**Exercise:** Next step is to add a reference line for your chosen p-value cutoff. Usually p < 0.05 or padj < 0.05. This is done by adding the layer `geom_hline` with the argument `linetype = "dashed"` which adds a dashed horisontal line at the specified y-intercept. Type `?geom_hline` in the console for more information and an example. Note that the y-intercept has to specified in the same scale as the y-axis.

<details>
  <summary>Solution</summary>
  
  
  ```R
  df_in %>%
  ggplot(aes(Log2FC, -log10(Pvalue))) +
  geom_point() +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed")
  ```
</details>

**Exercise:** Similarly to the exercise above we now add vertical reference lines for the chosen fold change cutoff. This time we use `geom_vline` to add vertical reference lines. Note that the x-intercepts has to specified in the same scale as the x-axis and you have add both a postive and negative x-intercept, e.g `c(-log2(1.5), log2(1.5))` which corresponds to a 50% increase/decrease in fold change on the log2 scale.

<details>
  <summary>Solution</summary>
  
  
  ```R
  df_in |> 
    ggplot(aes(Log2FC, -log10(Pvalue))) +
    geom_point() +
    geom_hline(yintercept = -log10(0.05), linetype = "dashed") +
    geom_vline(xintercept = c(-log2(1.5), log2(1.5)), linetype = "dashed")
  ```
</details>

**Exercise:** Usually a symmetric volcano plot is preferred. There are multiple options how to do this. The `xlim` layer lets you easily set the x-axis limits, but to have full control of both the x-axis limits and the x-axis breaks/tick marks the layer `scale_x_continuous` is preferred. Type `?scale_x_continuous` in the console for more information and examples. Set the limits to `c(-3, 3)` and breaks to `seq(-3, 3)`

<details>
  <summary>Solution</summary>
  
  
  ```R
  df_in %>%
    ggplot(aes(Log2FC, -log10(Pvalue))) +
    geom_point() +
    geom_hline(yintercept = -log10(0.05), linetype = "dashed") +
    geom_vline(xintercept = c(-log2(1.5), log2(1.5)), linetype = "dashed") +
    scale_x_continuous(limits = c(-3, 3), breaks = seq(-3, 3))
  ```
</details>

**Exercise:** ggplot has a number of built-in themes that improves the display of the figure in an easy way. Some of the most used themes are `theme_classic()` and `theme_bw()`. Try them out by adding the layer `theme_classic()` or `theme_bw()` to your existing plot.

<details>
  <summary>Solution</summary>
  
  
  ```R
  df_in %>%
    ggplot(aes(Log2FC, -log10(Pvalue))) +
    geom_point() +
    geom_hline(yintercept = -log10(0.05), linetype = "dashed") +
    geom_vline(xintercept = c(-log2(1.5), log2(1.5)), linetype = "dashed") +
    scale_x_continuous(limits = c(-3, 3), breaks = seq(-3, 3)) +
    theme_classic() 
  ```
</details>

**Exercise:** Customize the colors to improve visualization of up- and down-regulated proteins. The preferred way is to create a new variable in the dataset to define which proteins up-regulated, down-regulated and unchanged according to y-axis p-value cutoff and x-axis fold change cutoff. This can be achieved by creating a variable in your dataset called `Expression`, using the `mutate` function and the case_when function as below

```R
df_in %>%
  mutate(
    Expression = case_when(
      Log2FC >= log2(1.5) & Pvalue <= 0.05 ~ "Up-regulated",
      Log2FC <= -log2(1.5) & Pvalue <= 0.05 ~ "Down-regulated",
      TRUE ~ "Unchanged"
    )
```

The next step is to define the colors for the three groups up, down and unchanged by adding the layer `scale_color_manual()`. Specify the three different colors in the values argument, e.g `c("blue3", "darkgrey", "firebrick2")`. Type `?scale_color_manual` in the consolse for more information and examples.

<details>
  <summary>Solution</summary>
  
  
```R
df_in %>%
  mutate(
    Expression = case_when(
      Log2FC >= log2(1.5) & Pvalue <= 0.05 ~ "Up-regulated",
      Log2FC <= -log2(1.5) & Pvalue <= 0.05 ~ "Down-regulated",
      TRUE ~ "Unchanged"
    )
  ) %>%
  ggplot(aes(Log2FC, -log10(Pvalue), col = Expression)) +
  geom_point() +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed") +
  geom_vline(xintercept = c(-log2(1.5), log2(1.5)), linetype = "dashed") +
  scale_x_continuous(limits = c(-3, 3), breaks = seq(-3, 3)) +
  theme_classic() +
  scale_color_manual(values = c("blue3", "darkgrey", "firebrick2"))
```
</details>

**Exercise:** As a last step we will add labels to the proteins of interest. There exists a lot of extension packages for `ggplot` to enhance the functionality by adding new geoms. Here we will use the package `ggrepel` to avoid overlapping text labels. Install the package `ggrepel` by running the command `install.packages("ggrepel")` and load the package. The `ggrepel` package makes text labels repel away from each other, away from data points, and away from edges of the plotting area. Let's annotate the top 10 most significant proteins above the fold change cutoff (this corresponds to R code `df_in %>% filter(abs(Log2FC) > log2(1.5)) %>% arrange(Pvalue) %>% slice(1:10)`). This can be done by adding the layer `geom_label_repel` or `geom_text_repel` depending on your preferred preferences of visualization of the labels. The R code for the layer `geom_label_repel` is

```R
  geom_label_repel(
    data = df_in %>% filter(abs(Log2FC) > log2(1.5)) %>% arrange(Pvalue) %>% slice(1:10),
    aes(label = Gene),
    color = "black"
  )
```

<details>
  <summary>Solution</summary>
  
  
  ```R
 install.packages("ggrepel")
 library(ggrepel)

 df_in %>%
  mutate(
    Expression = case_when(
      Log2FC >= log2(1.5) & Pvalue <= 0.05 ~ "Up-regulated",
      Log2FC <= -log2(1.5) & Pvalue <= 0.05 ~ "Down-regulated",
      TRUE ~ "Unchanged"
    )
  ) %>%
  ggplot(aes(Log2FC, -log10(Pvalue), col = Expression)) +
  geom_point() +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed") +
  geom_vline(xintercept = c(-log2(1.5), log2(1.5)), linetype = "dashed") +
  scale_x_continuous(limits = c(-3, 3), breaks = seq(-3, 3)) +
  theme_classic() +
  scale_color_manual(values = c("blue3", "darkgrey", "firebrick2")) +
  geom_label_repel(
    data = df_in %>% filter(abs(Log2FC) > log2(1.5)) %>% arrange(Pvalue) %>% slice(1:10),
    aes(label = Gene),
    color = "black"
  )
  ```
</details>

_Developed by Björn Andersson and Jari Martikainen 2025_