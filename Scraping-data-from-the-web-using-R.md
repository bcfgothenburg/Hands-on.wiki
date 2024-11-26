Hands on Exercises Scraping data from the web using R
================
## Packages

First we install and load all the required packages:

```{R}
# tidyverse
install.packages("tidyverse")

library(tidyverse)
library(rvest)
```
Web scraping is the automated process of extracting data from websites. By parsing HTML code, we can extract data into a structured data format that is suitable for analysis and visualization.

Web scraping can raise ethical concerns. Accessing and using website data without explicit permission is often considered unethical. To avoid legal and ethical issues, always respect a website's terms of use and seek permission for large-scale scraping.

Have a look at [Introduction to how the Web is Written and rvest](https://bookdown.org/f_lennert/workshop-ukraine/introduction-to-how-the-web-is-written-and-rvest.html) which includes a crash course in HTML structures and CSS selectors. We will use the R package `rvest` to scrape data. The [rvest homepage](https://rvest.tidyverse.org/) contains information and examples of the different functions included in the package.

## Scraping data
In exercise 1 we will scrape average monthly temperature measurements from Stockholm, Sweden. The data consists of monthly averages from 1900 to 2023 and will be scraped from the webpage [https://miljobarometern.stockholm.se/klimat/klimat-och-vaderstatistik/manadsmedeltemperatur](https://miljobarometern.stockholm.se/klimat/klimat-och-vaderstatistik/manadsmedeltemperatur)

### Exercises

**Exercise:** Go to the webpage above. Click on Tabell next to Diagram to familiarize yourself with the data and the data format. Thereafter, hover the mouse over the table header `Temperatur vid Observatorielunden, månadsmedelvärden`, right click and select Inspect. Withing the Inspector tab, try to identify the table tag that contains the data. 

<details>
  <summary>Hint</summary>
  
  
  ```R
  # Look for a line of code starting with
  <table id=
  ```
</details>

<details>
  <summary>Solution</summary>
  
  
  ```R
  <table id="mbDataTable" class="Grid HideCol1 Loading" data-mb-init="{&quot;defaultSortColumns&quot;: [&quot;rowid&quot;], &quot;sortColumns&quot;: [&quot;measurearea&quot;], &quot;descColumns&quot;: [], &quot;group&quot;: false, &quot;hiddenColumns&quot;: [&quot;rowid&quot;]}">
  ```
</details>

**Exercise:** What is the id-attribute for the table that we are going to scrape?

<details>
  <summary>Solution</summary>
  
  
  ```R
  mbDataTable
  ```
</details>

**Exercise:** Copy the link from the browsers address bar, use the `rvest` function `read_html()` to parse in the HTML page into R and save the parsed HTML page into an object called `tempdata`. HINT: Type `?read_html` into the console to get more information about the function and an example of how to use it.

<details>
  <summary>Solution</summary>
  
  
  ```R
  tempdata <- read_html("https://miljobarometern.stockholm.se/klimat/klimat-och-vaderstatistik/manadsmedeltemperatur/table#mbContentMenu")
  ```
</details>

**Exercise:** Have a look at `tempdata` by typing tempdata in the console. Next use pipe tempdata to the `rvest` function `html_element()` with the argument `css = "#mbDataTable"` to extract the table with id-attribute mbDataTable. To get the scraped data into data frame format pipe it further to `html_table()`

<details>
  <summary>Solution</summary>
  
  
  ```R
  tempdata %>%
  html_element(css = "#mbDataTable") %>%
  html_table() 
  ```
</details>

**Exercise:** Save the data from the previous exercise to the object `temptable`

<details>
  <summary>Solution</summary>
  
  
  ```R
  temptable <- tempdata %>%
  html_element(css = "#mbDataTable") %>%
  html_table() 
  ```
</details>

**Exercise:** The column names in temptable are poorly named. Rename the by piping temptable to

  ```R
  rename(
    month = `Mätområde`,
    year = Datum,
    temp = `Värde (°C)`
  )
  ```

and save it to the temptable object.

<details>
  <summary>Solution</summary>
  
  
  ```R
  tempdata <- tempdata %>%
    html_element(css = "#mbDataTable") |>
    html_table() |>
    rename(
      month = `Mätområde`,
      year = Datum,
      temp = `Värde (°C)`
    )
  ```
</details>

**Exercise:** To clean and prepare the data for plotting. We need to perform some data wrangling and cleaning. First you must make the column temp into a numeric column by replacing commas with dots. A proper date format is YYYY-MM-DD and so far you only have YYYY-MM. The midpoint of each month is 15 so you can set DD = 15.

<details>
  <summary>Solution</summary>
  
  
  ```R
  tempdata <- tempdata %>%
    mutate(
      temp = as.numeric(str_replace(temp, ",", ".")), # as.numeric to convert characters to numeric
      date = str_c(year, month, "15", sep = "-"),     # concatenate to year-month-15
      date = ymd(date, locale = "sv_SE"),             # transform into a swedish standard date format
      month = fct_inorder(month)                      # order factor levels 
    ) 
  ```
</details>

**Exercise:** Visualize the results by piping `tempdata` to `ggplot` with arguments `aes(date, temp, col = month)` and add the layers `geom_point()`, `geom_smooth()` with arguments `method = "lm", col = "red"` to add regression lines. Apply the theme `theme_classic()` to make the plot visually appealing. In the last step split the data by month by adding `facet_wrap()` with arguments `vars(month), ncol = 6` to the plot. What do you see?

<details>
  <summary>Solution</summary>
  
  
  ```R
  tempdata %>%
    ggplot(aes(date, temp, col = month)) +
    geom_point(size = 1) +
    geom_smooth(method = "lm", col = "red") +
    theme_classic() +
    facet_wrap(vars(month), ncol = 6)
  ```
</details>

<details>
  <summary>Solution</summary>
  
  
  ```R
  # You see the trends over time per month from year 1900 to 2023. 
  # There seems to be an increase in average temperature.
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