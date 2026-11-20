# Hands on Exercises Publication ready figures

Publication-ready figures make your data effortless to read by fulfilling six core criteria:

* **Self-explanatory**: A reader can grasp the main finding immediately without hunting through the main text.
* **Plain-language axes with units**: Raw variable names are replaced with clear labels and units in parentheses (e.g., Time to discontinuation (days)).
* **Legible at final print size**: Text, line weights, and data points remain crisp and readable when scaled down to a single or double journal column.
* **Intentional, accessible color**: Color encodes data rather than decorates, using colorblind-safe, high-contrast palettes that still work in grayscale.
* **Zero visual clutter:** Unnecessary gridlines, borders, redundant legends, and 3D effects are stripped away so the data stands out.
* **Honest scale and uncertainty**: Axes start at zero where appropriate (especially bar charts), and error bars, confidence intervals, or raw data points are clearly shown and defined.


First we install and load all the required packages:


```R
install.packages("tidyverse")
```