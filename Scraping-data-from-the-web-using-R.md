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
In this exercise we will scrape average monthly temperature measurements from Stockholm, Sweden. The data consists of monthly averages from 1900 to 2023 and will be scraped from the webpage [https://miljobarometern.stockholm.se/klimat/klimat-och-vaderstatistik/manadsmedeltemperatur](https://miljobarometern.stockholm.se/klimat/klimat-och-vaderstatistik/manadsmedeltemperatur).



### Exercises

**Exercise:** As a first exercise, let's explore the code used in the demo to scrape pole vault data from Wikipedia. We'll focus on extracting data from the second table of the tables with class "wikitable", which contains the information we need. You can experiment with different parts of the code to try to understand what it does.

<details>
  <summary>Solution: What do you see?</summary>
  
  
  ```R
# Pole vault
vaultdata <- read_html("https://en.wikipedia.org/wiki/Men%27s_pole_vault_world_record_progression")

vaultdata %>%
  html_elements(".wikitable") %>%
  pluck(2) %>%
  html_table() %>%
  slice(-n()) %>% # remove last row which does not contain data
  mutate(
    Mark = parse_number(Mark),
    Date_corr = str_remove(Date, "\\[.\\]"),
    Date_new = mdy(Date_corr),
    Duplantis = as.integer(str_detect(Athlete, "Duplantis")) # indicator variable for Duplantis records
  ) %>%
  ggplot(aes(Date_new, Mark, col = factor(Duplantis))) +
  geom_point() +
  scale_color_manual(values = c("lightgrey", "firebrick3")) + # change colors
  theme_bw()
  ```
</details>


**Exercise:** Go to the [webpage for monthly temperature measurements from Stockholm](https://miljobarometern.stockholm.se/klimat/klimat-och-vaderstatistik/manadsmedeltemperatur). Click on Tabell next to Diagram to familiarize yourself with the data and the data format. Thereafter, hover the mouse over the table header `Temperatur vid Observatorielunden, månadsmedelvärden`, right click and select Inspect. Withing the Inspector tab, try to identify the table tag that contains the data. 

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
  temptable <- temptable %>%
    rename(
      month = `Mätområde`,
      year = Datum,
      temp = `Värde (°C)`
    )
  ```
</details>

**Exercise:** Take a look at temptable using the `head()` function. We need to perform some data wrangling and cleaning to prepare the data for plotting. First you must make the column temp into a numeric column by replacing commas with dots. A proper date format is YYYY-MM-DD and so far you only have YYYY-MM. The midpoint of each month is 15 so you can set DD = 15.

<details>
  <summary>Solution</summary>
  
  
  ```R
  temptable <- temptable %>%
    mutate(
      temp = as.numeric(str_replace(temp, ",", ".")), # as.numeric to convert characters to numeric
      date = str_c(year, month, "15", sep = "-"),     # concatenate to year-month-15
      date = ymd(date, locale = "sv_SE"),             # transform into a swedish standard date format
      month = fct_inorder(month)                      # order factor levels 
    ) 
  ```
</details>

**Exercise:** Take a look at temptable using the function `head()` to esnure that everything looks good. Visualize the results by piping `temptable` to `ggplot` with arguments `aes(date, temp, col = month)` and add the layers `geom_point()`, `geom_smooth()` with arguments `method = "lm", col = "red"` to add regression lines. Split the data by month by adding `facet_wrap()` with arguments `vars(month), ncol = 6` to the plot. What do you see? In the last step, apply the theme `theme_classic()` to make the plot visually appealing.

<details>
  <summary>Solution</summary>
  
  
  ```R
  head(temptable)

  temptable %>%
    ggplot(aes(date, temp, col = month)) +
    geom_point(size = 1) +
    geom_smooth(method = "lm", col = "red") +
    facet_wrap(vars(month), ncol = 6) +
    theme_classic()
  ```
</details>

<details>
  <summary>Solution: What do you see?</summary>
  
  
  ```R
  # You see the trends over time per month from year 1900 to 2023. 
  # There seems to be an increase in average temperature.
  ```
</details>



_Developed by Björn Andersson and Jari Martikainen 2024_