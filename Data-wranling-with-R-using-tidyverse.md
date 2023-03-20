Hands on Exercises Data wranling with R using tidyverse
================
## Background - Tidyverse
Tidyverse is a powerful set of tools used for data manipulation and visualization, including tools like `dplyr` and `ggplot2`. 
`dplyr` is used to manipulate data by filtering, sorting, and summarizing a dataset. More info at https://dplyr.tidyverse.org/

## Background - Data preparation and preprocessing
Data preparation and preprocessing is done to prepare data for further analytics/visualization.
Majority of the time is spent on this rather than analytics (about 50-80% of the time).
## Tidy data
Tidy data makes data manipulation, modelling and visualization easier.
Tidying your data means storing it in a consistent form. When your data is tidy, each column is a variable, and each row is an observation. 
Once you have tidy data, a common first step is to transform it. 
Transformation includes narrowing in on observations of interest (data from a certain year, all cars with a certain color), 
creating new variables that are functions of existing variables (like computing BMI from height and weight), and calculating summary statistics (like counts or means). Together, tidying and transforming are called wrangling.
## dplyr basics
Pipe operator `%>%`, passes object on left hand side right hand side `%>%` 

"Piping" with `%>%` makes code more readable, e.g.
```
iris %>%
  group_by(Species) %>%
  summarise(avg = mean(Sepal.Width)) %>%
  arrange(avg)
```
This can be interpreted as use dataset iris, group it on Species, use the summarise function to calculate the mean Sepal Width (variable avg) and arrange/sort it on the new variable avg. 

## dplyr verbs

`mutate()` adds new columns that are functions of existing columns

`select()` keep columns based on their names.

`filter()` keep rows matching a condition.

`summarise()` reduces multiple values down to a single summary.

`arrange()` changes the ordering of the rows.

Other frequently used: `rename()`, `distinct()`, `drop_na()`, `left_join()` etc.


These all combine naturally with `group_by()` which allows you to perform any operation "by group".
If you need help just use the help function or simply `?`, for example `?mutate`. By scrolling down to the examples for the functions you have a good way to learn how to use the functions.

So lets start the first data wrangling with tidyverse excersise!
Good Luck\!

## Tidyverse: get started
First install and load the `tidyverse` package if you haven't yet.
```{r}
# install.packages("tidyverse")
library(tidyverse)
```

### Exercises
E1. Get to know the data in the built in dataset `mtcars` by using the following code
```{r}
?mtcars
head(mtcars)
summary(mtcars)
```
E2. Use the `filter` function to select all cars with 6 cylinders (variable cyl) in the dataset mtcars. HINT: use `?filter` to see an example.
```
mtcars %>% filter(cyl == 6)
```
E3. Use the `filter` function to select all cars with 6 cylinders (variable cyl) that can drive more than 20 miles per gallon (variable mpg) in the dataset mtcars.
```
mtcars %>% filter(cyl == 6, mpg > 20)
```
E4. Use the `select` function to select variable cyl and gear in the dataset mtcars. HINT: use `?select` to see an example.
```
mtcars %>% select(cyl, gear)
```
E5. Use the `select` function to select the first five columns and the last column in the dataset mtcars. HINT: use the `names` function to display the column names and thereafter use `:` within the select function to select the five first columns. Example: `select(first_column_name:fifth_column_name, last_column_name)`
```
names(mtcars)
mtcars %>% select(mpg:drat, carb)
```
E6. Use the `mutate` function to create a new variable called liter_per_10km which is the ratio of 23.52 and mpg in the dataset mtcars. HINT: use `?mutate` to see an example.
```
mtcars %>% mutate(liter_per_10km = 23.52/mpg)
```
E7. Use the following code to recode the numeric column am to a factor column called am_recoded where  0 = Automatic, 1 = Manual.

`mtcars %>% mutate(am_recoded = recode(mtcars$am, "0" = "Automatic", "1" = "Manual"))`

Now extract the newly created column am_recoded using `select` or `pull` and pipe it to `table` function to get a table displaying the number of cars that are automatic and manual

```
mtcars %>% mutate(am_recoded = recode(mtcars$am, "0" = "Automatic", "1" = "Manual")) %>% select(am_recoded) %>% table
```

E8. Use the `group_by` and `summarise` functions to calculate the mean horsepower (variable hp) grouped by number of cylinders (variable cyl) in the dataset mtcars. HINT: use `?group_by` and `?summarise` to see examples. And finally sort the data using `arrange(desc(mean_hp))`
```
mtcars %>% 
  group_by(cyl) %>% 
  summarise(mean_hp = mean(hp, na.rm = TRUE) ) %>%
  arrange(desc(mean_hp))
```

E9. Combine what you have learned so far: Use the `mutate` function to create a new variable called liter_per_10km (as above) which is the ratio of 23.52 and mpg in the dataset mtcars
Use the `group_by` and `summarise` functions to calculate the mean and max fuel consumption liter_per_10km grouped by number of cylinders (variable cyl). What do you have left?
```
mtcars %>%
  mutate(liter_per_10km = 23.52/mpg) %>% 
  group_by(cyl) %>%
  summarise(mean_liter_per_10km = mean(liter_per_10km, na.rm = TRUE),
            max_liter_per_10km = max(liter_per_10km, na.rm = TRUE))
```
Good Luck\!
***
####### part 2 ######
## Tidyverse: more data wrangling
First install and load the tidyverse package if you haven't yet. 
```{r}
# install.packages("tidyverse")
library(tidyverse)
# install.packages("broom")
library(broom)
```
E1. Remove duplicated rows in your dataset using the `distinct` function
First create duplicated sample data by running `test_data <- rbind(mtcars, mtcars)` which binds two identical datasets together.
Check number if rows in the data frame by using the command `nrow` and remove the duplicated rows by using the `distinct` function and use `nrow` again to check it worked. HINT: use `?distinct` to see an example. 
```
test_data <- rbind(mtcars, mtcars)
nrow(test_data)
test_data <- test_data %>% distinct
nrow(test_data)
```
E2. Missing values: first create some sample data.
```{r}
df <- data.frame(A = c(2,NA,9,NA),                 
                 B = c(4,NA, 55,66),                 
                 C = c(3,44,1,22))
```
and run the `tidy` function from the broom package to get an overview of the dataset. Now replace all NAs with the median for variable A using `mutate` and `replace` function in R. HINT: use `?replace` to see an example. 
If you have time try do it for all variable using `mutate_all` function. Hint use `.`, which refers to all the columns to which the functions in `funs` are applied. 
```
tidy(df)
df %>% mutate(A = replace(A, is.na(A), median(A, na.rm = TRUE)))
df %>% mutate_all(funs(replace(., is.na(.), median(., na.rm = TRUE))))
```
E3. Count observation in a dataset: first count the observation in the dataset `mtcars` by using the `tally` function and thereafter the `count` function on the cyl variable and note the difference. HINT: use `?count`and `?tally` to see examples. 
Thereafter and count/tally to the dataset in the dataset mtcars by using the `add_tally` function and therafter the `add_count` function on the cyl variable and note the difference. HINT: use `?add_tally`and `?add_count` to see examples. 
```
mtcars %>% tally()
mtcars %>% count(cyl)
mtcars %>% add_tally()
mtcars %>% add_count(cyl)
```
E4. Counting unique values of a variable: use the `n_distinct` function to count the number of unique values for the cyl variable in the `mtcars` dataset. HINT: use `?n_distinct` to see an example. 
```
mtcars %>% summarise(n = n_distinct(cyl))
```

_Developed by Björn Andersson and Jari Martikainen 2023_