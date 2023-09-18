Hands on Exercises scatter plots 
================
  
  Data preprocessing
------------------
  
  Start by downloading our toy dataset from [here](https://raw.githubusercontent.com/bcfgothenburg/Hands-on/master/scatterdata.txt) (right click and save as) and save it in a folder of your choice. Now set your working directory to the one containing your data by typing the following in R console

**Note:** In Windows, when specifying a directory path in R you will get an error if the directory path contains a backslash. If you saved your data to `c:\myprojects\project1` then you have two options:
  
  * Use two backslashes instead of a single one:
```r
setwd("c:\\myprojects\\project1")
```

* Use a forward slash:
```r
setwd("c:/myprojects/project1")
```

Now read in the data
```r
indata <- read.table("scatterdata.txt", header = TRUE, sep="\t", stringsAsFactors=TRUE)
```

Scatter plots with ggplot2
-------------------
  
  Start by loading the ggplot2 package
```r
# install.packages("ggplot2")
library("ggplot2")
```

If you don't have it installed you can install it by uncommenting the first line which is done by removing the hashtag (#).

We are going to use the `ggplot` function so let's take a look at the documentation

```r
?ggplot2
?ggplot
```
Below is some useful links from the documentation

```
# Useful links:   
# http://ggplot2.tidyverse.org 
# https://github.com/tidyverse/ggplot2
```


E1. Get to know the data by using the following code
```r
head(indata)
summary(indata)
```

You should see that the data consists of id, gender, height and weight. The task is to create scatter plots for height and weight.

Let's start with the basics!
Note that there are two alternatives writing your code. Both have it's advantages. 

```r
ggplot(data = indata, aes(x = height, y = weight)) + 
  geom_point()
  
ggplot(data = indata) + 
  geom_point(aes(x = height, y = weight))
  
```

There are som basic option for a scatter plot that is controlled via geom_point (size, shape, color)
E2. Let's start customising the plot above by using the geom_point() options `size=2`, `shape=23` and `color="blue"`

<details>
  <summary>Solution E2</summary>
  
  
  ```R
ggplot(data = indata, aes(x = height, y = weight)) + 
  geom_point(size=2, shape=23, color="blue")
  ```
</details>


E3. Let's customise the plot some more, now using `aes()` in combination with the factor variable `gender` from the indata. Set `color=gender`

<details>
  <summary>Solution E3</summary>
  
  
  ```R
ggplot(data = indata, aes(x = height, y = weight, color=gender)) + 
  geom_point(size=2)
  ```
</details>

E4. There exists a lot of built-in themes of which two of the most popular are `theme_classic()` and `theme_bw()`. Reuse the code above and add `theme_classic()` as a layer

<details>
  <summary>Solution E4</summary>
  
  
  ```R
ggplot(data = indata, aes(x = height, y = weight, color=gender)) + 
  geom_point(size=2) +
  theme_classic()
  ```
</details>

E5. Next step is to add custom colors using the function `scale_color_manual(values=c("black", "#E69F00")`.
Tip: You can easily explore colors by using the tool [ColorBrewer](https://colorbrewer2.org/)

<details>
  <summary>Solution E5</summary>
  
  
  ```R
ggplot(data = indata, aes(x = height, y = weight, color=gender)) + 
  geom_point(size=2) +
  theme_classic() +
  scale_color_manual(values=c("black", "#E69F00"))
  ```
</details>

E6. Next step is to add custom shape using the function `scale_shape_manual(values=c(18, 19))`.
Tip: You can see all the available shapes using the command: `plot(1:25, pch=1:25)`

<details>
  <summary>Solution E6</summary>
  
  
  ```R
ggplot(data = indata, aes(x = height, y = weight, color=gender, shape=gender)) + 
    geom_point(size=2) +
    theme_classic() +
    scale_color_manual(values=c("black", "#E69F00")) + 
    scale_shape_manual(values=c(16, 17))
  ```
</details>

E6. Add x- and y-labels using `xlab("Height (cm)")` and `ylab("Weight (kg)")`

<details>
  <summary>Solution E6</summary>
  
  
  ```R
ggplot(data = indata, aes(x = height, y = weight, color=gender, shape=gender)) + 
    geom_point(size=2) +
    theme_classic() +
    scale_color_manual(values=c("black", "#E69F00")) + 
    scale_shape_manual(values=c(16, 17)) + 
    xlab("Height (cm)") +
    ylab("Weight (kg)")
  ```
</details>


E7. You can specify both x- and y-limits. Here we change the y-limits using the command `xlim(c(70, NA))` to get a tick-mark at height 70 cm and `ylim(c(NA, 40))` to get a tick-mark at weight 40 kg

<details>
  <summary>Solution E7</summary>
  
  
  ```R
ggplot(data = indata, aes(x = height, y = weight, color=gender, shape=gender)) + 
    geom_point(size=2) +
    theme_classic() +
    scale_color_manual(values=c("black", "#E69F00")) + 
    scale_shape_manual(values=c(16, 17)) + 
    xlab("Height (cm)") +
    ylab("Weight (kg)") +
    xlim(c(70, NA)) +
    ylim(c(NA, 40))
  ```
</details>


E7. Try moving the legend to the top by adding the layer `theme(legend.position="top")` (five possible position options: top, right, bottom. left and none). Keep it if you like it.

<details>
  <summary>Solution E7</summary>
  
  
  ```R
ggplot(data = indata, aes(x = height, y = weight, color=gender, shape=gender)) + 
    geom_point(size=2) +
    theme_classic() +
    scale_color_manual(values=c("black", "#E69F00")) + 
    scale_shape_manual(values=c(16, 17)) + 
    xlab("Height (cm)") +
    ylab("Weight (kg)") +
    xlim(c(70, NA)) +
    ylim(c(NA, 40)) + 
    theme(legend.position="top")
  ```
</details>


E8. To fine tune the figure you can customize both the axis title and axis text size by specifying the arguments 
```R
axis.title.x = element_text(size = 13), 
axis.title.y = element_text(size = 13), 
axis.text.x = element_text(size = 12), 
axis.text.y = element_text(size = 12)
```
to the `theme()` layer. Experiment with the size setting.

<details>
  <summary>Solution E8</summary>
  
  
  ```R
ggplot(data = indata, aes(x = height, y = weight, color=gender, shape=gender)) + 
    geom_point(size=2) +
    theme_classic() +
    scale_color_manual(values=c("black", "#E69F00")) + 
    scale_shape_manual(values=c(16, 17)) + 
    xlab("Height (cm)") +
    ylab("Weight (kg)") +
    xlim(c(70, NA)) +
    ylim(c(NA, 40)) + 
    theme(axis.title.x = element_text(size = 13),
         axis.title.y = element_text(size = 13),
         axis.text.x = element_text(size = 12),
         axis.text.y = element_text(size = 12))
  ```
</details>



Let's add an abline using geom_smooth(). Type ?geom_smooth for more info.
1st for the total group and after that for a sub group.
```r
ggplot(data = indata, aes(x = height, y = weight)) + 
  geom_point(size=2, aes(shape=factor(gender), color=factor(treatment)))+
  geom_smooth(method=lm,  linetype="dashed", color="darkred", fill="blue")

ggplot(data = indata, aes(x = height, y = weight, color=factor(treatment))) + 
  geom_point(size=2)+
  geom_smooth(method=lm,  linetype="dashed", se=FALSE, , fullrange=TRUE)   
   
```

Now it's time to make the plot look "better"!
-------------
  We can customize the plot with a theme, title, legend etc (if needed a look at the documentation or a cheat sheet).
  
```r
ggplot(data = indata, aes(x = height, y = weight, color=factor(treatment))) + 
  geom_point(aes(shape=factor(gender), size=factor(treatment+1)))+
  # add  abline, many options see ?geom_smooth
  geom_smooth(method=lm,  linetype="dashed", se=FALSE, fullrange=TRUE) +
 
  # Change the point sizes, shapes and colors manually
  scale_shape_manual(values=c(3, 16))+ # need to add shape to aes
  scale_color_manual(values=c('#999999','#E69F00'))+ # look at http://colorbrewer2.org/ for colors
  scale_size_manual(values=c(2,3))+ # need to size add to aes
  
  # abline horizontal
  geom_hline(yintercept=10, color="blue", size=3) + 
  # abline vertical
  geom_vline(xintercept=80, color="lightblue", size=1)+
  
  # # set the x and y limits
  expand_limits(x=c(0,135), y=c(0, 40))+
  
  # Modify legend title + titles
  labs(color = "Treatment")+ # change legend for aes color
  guides(size=FALSE, shape=FALSE)+ # only legend for color
  #labs(title="Plot of height vs weight", x ="Height (cm)", y = "Weight (kg)") # alternative to ggtitle, xlab and ylab
  ggtitle("Plot of height vs weight") +
  xlab("Height (cm)") + 
  ylab("Weight (kg)")+
  
  # add a theme, many to choose from
  theme_classic()+ # removes borders and grid
  # cusomise theme many options ?theme
  theme(legend.position="right", legend.title = element_text(color = "blue", size = 10),
        legend.text = element_text(color = "red"))+ # to move legend postion and change color
  theme(plot.title = element_text(hjust = 0.5, color = "pink", size = 20),
        axis.title.x = element_text(color = "yellow", size = 15),
        axis.title.y = element_text(color = "purple", size = 15),
        axis.text.x = element_text(color = "green", size = 8),
        axis.text.y = element_text(color = "orange", size = 8))+
  
  ## and labels for the point in the plot with cut-off 
  geom_text(aes(label=ifelse(height>125,as.character(id),'')),hjust=0,vjust=0, color="lightgreen")+
  annotate("text", x = c(90), y = c(35), label = c("Colors are funny right?") , color="brown",
           size=7 , angle=25, fontface="bold")
  # annotate("text", x = c(80), y = c(35), label = paste0("r-squared=",r2, ", pval=",pval) , color="brown",
  #        size=4 , angle=0, fontface="bold")
  
  
r2<- round(summary(lm(weight ~ height, indata))$r.squared,2)
pval<- summary(lm(weight ~ height, indata))$coef[2,4]
pval<-format.pval(pv = pval, 
            # digits : number of digits, but after the 0.0
            digits = 2, 
            
            # eps = the threshold value above wich the 
            # function will replace the pvalue by "<0.0xxx"
            # eps = 0.0001, 
            
            # nsmall = how much tails 0 to keep if digits of 
            # original value < to digits defined
            nsmall = 3)

```
Change the colors and settings as you prefer them!
Save the figure when you are happy with the layout and colors! 
```r
## save figure
tiff(filename="scatter.tif", width = 6.66*1.314, height = 6.66, res = 600,units = "in",compression = c("lzw"))
# put here your code for the plot
## end scatter.fig
dev.off()
```

_Developed by Björn Andersson, 2019_