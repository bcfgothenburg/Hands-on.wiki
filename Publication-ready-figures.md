# Hands-on exercises: Publication-ready figures in R

In this session, we will use `ggplot2` and `ggpubr` to develop exploratory scatterplots and boxplots into figures suitable for publication. We will adjust colours, shapes, labels and themes, and add correlation coefficients and p-values.
## Packages and data
First, install the packages if they are not already installed, then load them:
```r
# Install packages if needed
install.packages(c("tidyverse", "ggpubr"))
# Load packages
library(tidyverse) # loads ggplot2
library(ggpubr)
```
We will use the built-in `iris` dataset. It contains measurements from 150 flowers belonging to three species:
- `Petal.Length`: petal length in cm
- `Sepal.Length`: sepal length in cm
- `Species`: species of iris
The examples use the base R pipe `|>`, available in R 4.1.0 and later.
## Exercises
### Scatterplot
**E1:** Explore the `iris` dataset using `head()` and `summary()`. Then create a scatterplot with petal length on the x-axis and sepal length on the y-axis.
**HINT:** Use `ggplot(aes(...))` and `geom_point()`.

<details>
<summary>Solution</summary>


```R
head(iris)
summary(iris)

iris %>%
  ggplot(aes(Petal.Length, Sepal.Length)) +
  geom_point()
```
</details>

**E2:** Colour the points according to `Species`. Add `theme_classic()` to change the appearance of the plot.
**HINT:** Map `col = Species` inside `aes()`.
<details>
<summary>Solution</summary>


```r
iris %>%
  ggplot(aes(Petal.Length, Sepal.Length, col = Species)) +
  geom_point() +
  theme_classic()
```
</details>

**E3:** Improve the labels and text in E2:
- Set the base font size to 13.
- Change the axis labels to “Petal length (cm)” and “Sepal length (cm)”.
- Add the title “Petal length vs Sepal length” and centre it.
- Move the legend inside the plot using `legend.position = c(0.12, 0.9)`.
**HINT:** Use `theme()`, `xlab()`, `ylab()` and `ggtitle()`.
<details>
<summary>Solution</summary>


```r
iris %>%
  ggplot(aes(Petal.Length, Sepal.Length, col = Species)) +
  geom_point() +
  theme_classic() +
  theme_classic(base_size = 13) +
  theme(
    legend.position = c(0.12, 0.9),
    plot.title = element_text(hjust = 0.5)
  ) +
  xlab("Petal length (cm)") +
  ylab("Sepal length (cm)") +
  ggtitle("Petal length vs Sepal length")
```
</details>

**E4:** Change the colours to `"#c00000"`, `"black"` and `"#4f81be"`. Also give each species a different point shape using `scale_shape_manual(values = 15:17)` and set the point size to 2.
Why might using both colour and shape help readers distinguish the groups?
**HINT:** Add `shape = Species` inside `aes()` and use `scale_color_manual()`.
<details>
<summary>Solution</summary>


```r
iris %>%
  ggplot(aes(
    Petal.Length, Sepal.Length,
    col = Species, shape = Species
  )) +
  geom_point(size = 2) +
  theme_classic(base_size = 13) +
  theme(
    legend.position = c(0.12, 0.9),
    plot.title = element_text(hjust = 0.5)
  ) +
  xlab("Petal length (cm)") +
  ylab("Sepal length (cm)") +
  ggtitle("Petal length vs Sepal length") +
  scale_color_manual(values = c("#c00000", "black", "#4f81be")) +
  scale_shape_manual(values = 15:17)
```
Different shapes help distinguish the groups when colours are difficult to tell apart or when the figure is printed in grayscale.
</details>

**E5:** Add a linear regression line and its confidence band for each species. Then add Pearson’s correlation coefficient and p-value using `stat_cor()`.
Move the legend to the top and remove its title. Check that the correlation labels are readable and do not overlap the points.
**HINT:** Use `geom_smooth(method = "lm", se = TRUE)` and `stat_cor(method = "pearson")`.
<details>
<summary>Solution</summary>


```r

iris %>%
  ggplot(aes(
    Petal.Length, Sepal.Length,
    col = Species, shape = Species
  )) +
  geom_point(size = 2) +
  theme_classic(base_size = 13) +
  theme(
    legend.position = c(0.12, 0.9),
    plot.title = element_text(hjust = 0.5)
  ) +
  xlab("Petal length (cm)") +
  ylab("Sepal length (cm)") +
  ggtitle("Petal length vs Sepal length") +
  scale_color_manual(values = c("#c00000", "black", "#4f81be")) +
  scale_shape_manual(values = 15:17) +
  theme(
    legend.position = "top",
    legend.title = element_blank()
  ) +
  geom_smooth(
    method = "lm",
    se = TRUE,
    show.legend = FALSE
  ) +
  stat_cor(
    method = "pearson",
    label.x.npc = 0.03,
    label.y.npc = 1,
    p.accuracy = 0.01,
    show.legend = FALSE
  )
```
The plot shows a separate fitted line and correlation for each species because `Species` is mapped to colour and shape. If labels overlap, experiment with their positions. The band shows uncertainty around the fitted mean, and the correlation describes association rather than causation.
</details>

### Boxplot
**E6:** Create an exploratory boxplot showing `Sepal.Length` for each `Species`.
**HINT:** Use `geom_boxplot()`.
<details>
<summary>Solution</summary>


```r
iris %>%
  ggplot(aes(Species, Sepal.Length)) +
  geom_boxplot()
```
</details>

**E7:** Fill the boxes according to species and add `theme_classic()`.
**HINT:** Add `fill = Species` inside `aes()`.
<details>
<summary>Solution</summary>


```r
iris %>%
  ggplot(aes(Species, Sepal.Length, fill = Species)) +
  geom_boxplot() +
  theme_classic()
```
</details>

**E8:** Add the individual observations using `geom_jitter()`. Set the box width to 0.4, remove the legend, set the base font size to 13 and label the y-axis “Sepal length (cm)”.
Hide the boxplot’s separate outlier symbols so that observations shown by `geom_jitter()` are not drawn twice.
**HINT:** Use `outlier.shape = NA` in `geom_boxplot()` and `width = 0.1` in `geom_jitter()`.
<details>
<summary>Solution</summary>


```r
iris %>%
  ggplot(aes(Species, Sepal.Length, fill = Species)) +
  geom_boxplot(width = 0.4, outlier.shape = NA) +
  geom_jitter(width = 0.1, height = 0) +
  theme_classic(base_size = 13) +
  theme(legend.position = "none") +
  ylab("Sepal length (cm)")
```
Here, `outlier.shape = NA` hides the boxplot’s separate outlier symbols while retaining the observations for the axis scale. The jitter layer still displays them.
</details>

**E9:** Add pairwise Wilcoxon tests between the three species using `stat_compare_means()`. Specify the three comparisons and inspect the p-values on the plot.
**HINT:** The `comparisons` argument takes a list of pairs, for example `list(c("setosa", "versicolor"), ...)`.
<details>
<summary>Solution</summary>


```r
iris %>%
  ggplot(aes(Species, Sepal.Length, fill = Species)) +
  geom_boxplot(width = 0.4, outlier.shape = NA) +
  geom_jitter(width = 0.1, height = 0) +
  theme_classic(base_size = 13) +
  theme(legend.position = "none") +
  ylab("Sepal length (cm)") +
  stat_compare_means(
    comparisons = list(
      c("setosa", "versicolor"),
      c("setosa", "virginica"),
      c("versicolor", "virginica")
    ),
    method = "wilcox.test"
  )
```
The displayed p-values are **unadjusted** for the three comparisons. When reporting results, state the test and consider an appropriate multiple-testing adjustment. For adjusted pairwise p-values, `geom_pwc()` is one alternative. [ggpubr documentation](https://rpkgs.datanovia.com/ggpubr/reference/stat_compare_means.html)
</details>

### Export
**E10: Optional challenge.** Save the final scatterplot and boxplot as PDF files. Choose a width and height, then open the files and check whether the labels, points and annotations are readable at the intended size.
**HINT:** Use `ggsave()` and specify the plot explicitly.
<details>
<summary>Solution</summary>


```r
scatter_final <- iris %>%
  ggplot(aes(
    Petal.Length, Sepal.Length,
    col = Species, shape = Species
  )) +
  geom_point(size = 2) +
  theme_classic(base_size = 13) +
  theme(
    legend.position = c(0.12, 0.9),
    plot.title = element_text(hjust = 0.5)
  ) +
  xlab("Petal length (cm)") +
  ylab("Sepal length (cm)") +
  ggtitle("Petal length vs Sepal length") +
  scale_color_manual(values = c("#c00000", "black", "#4f81be")) +
  scale_shape_manual(values = 15:17) +
  theme(
    legend.position = "top",
    legend.title = element_blank()
  ) +
  geom_smooth(
    method = "lm",
    se = TRUE,
    show.legend = FALSE
  ) +
  stat_cor(
    method = "pearson",
    label.x.npc = 0.03,
    label.y.npc = 1,
    p.accuracy = 0.01,
    show.legend = FALSE
  )

ggsave(
  "iris_scatterplot.pdf",
  plot = scatter_final,
  width = 120,
  height = 100,
  units = "mm"
)

boxplot_final <- iris %>%
  ggplot(aes(Species, Sepal.Length, fill = Species)) +
  geom_boxplot(width = 0.4, outlier.shape = NA) +
  geom_jitter(width = 0.1, height = 0) +
  theme_classic(base_size = 13) +
  theme(legend.position = "none") +
  ylab("Sepal length (cm)") +
  stat_compare_means(
    comparisons = list(
      c("setosa", "versicolor"),
      c("setosa", "virginica"),
      c("versicolor", "virginica")
    ),
    method = "wilcox.test"
  )

ggsave(
  "iris_boxplot.pdf",
  plot = boxplot_final,
  width = 120,
  height = 100,
  units = "mm"
)
```
For a manuscript, check the journal’s required dimensions and file format before export.
</details>