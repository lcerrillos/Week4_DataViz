# Visualize Data
Luis Cerrillos

<!-- If you get the error "Error in list2(na.rm = na.rm, ...) : object 'ffi_list2' not found" do the following in the Console run:  
&#10;    remove.packages("rlang")
&#10;Then Restart R to be safe. Then run:
&#10;    install.packages("rlang")
&#10;and again restart R to be safe. That should fix the problem (which is a package dependency issue).   -->

Try your code again

## Your Turn 0

Add a setup chunk that loads the tidyverse packages.

``` r
head(mpg)
```

    # A tibble: 6 × 11
      manufacturer model displ  year   cyl trans      drv     cty   hwy fl    class 
      <chr>        <chr> <dbl> <int> <int> <chr>      <chr> <int> <int> <chr> <chr> 
    1 audi         a4      1.8  1999     4 auto(l5)   f        18    29 p     compa…
    2 audi         a4      1.8  1999     4 manual(m5) f        21    29 p     compa…
    3 audi         a4      2    2008     4 manual(m6) f        20    31 p     compa…
    4 audi         a4      2    2008     4 auto(av)   f        21    30 p     compa…
    5 audi         a4      2.8  1999     6 auto(l5)   f        16    26 p     compa…
    6 audi         a4      2.8  1999     6 manual(m5) f        18    26 p     compa…

## Your Turn 1

Run the code on the slide to make a graph. Pay strict attention to
spelling, capitalization, and parentheses!

``` r
#add code

ggplot(mpg) +
  geom_point(mapping = aes(x = displ, 
                           y = hwy))
```

![](week-4-visualize-exercises_files/figure-commonmark/Scatter%20Plot-1.png)

## Your Turn 2

Replace this scatterplot with one that draws boxplots. Use the
cheatsheet. Try your best guess.

``` r
ggplot(data = mpg) +
  geom_boxplot(mapping = aes(x = class, 
                           y = hwy))
```

![](week-4-visualize-exercises_files/figure-commonmark/Boxplot-1.png)

## Your Turn 3

Make a histogram of the `hwy` variable from `mpg`. Hint: do not supply a
y variable.

``` r
ggplot(data = mpg) +
  geom_histogram(mapping = aes(x = hwy))
```

    `stat_bin()` using `bins = 30`. Pick better value with `binwidth`.

![](week-4-visualize-exercises_files/figure-commonmark/Basic%20Histogram-1.png)

## Your Turn 4

Use the help page for `geom_histogram` to make the bins 2 units wide.

``` r
ggplot(data = mpg) +
  geom_histogram(mapping = aes(x = hwy), 
                 binwidth = 2,
                 alpha = 0.5,
                 fill = "#00802b",
                 color = "black")
```

![](week-4-visualize-exercises_files/figure-commonmark/Histogram%20With%20modifiers-1.png)

## Your Turn 5

Add `color`, `size`, `alpha`, and `shape` aesthetics to your graph.
Experiment.

``` r
ggplot(data = mpg) +
  geom_point(mapping = aes(x = displ, 
                           y = hwy,
                           color = class))+
  labs(x = "Engine Size Displacement(L)",
       y = "Highway Mileage (mpg)",
       color = "Class of vehicle",
       title = "The Bigger the engine the less mileage we get on the highway") + 
  theme_light()
```

![](week-4-visualize-exercises_files/figure-commonmark/Discerning%20Class%20by%20Color-1.png)

## Help Me

What do `facet_grid()` and `facet_wrap()` do? (run the code, interpret,
convince your group)

``` r
# Makes a plot that the commands below will modify
q <- ggplot(mpg) + geom_point(aes(x = displ, y = hwy))

q + facet_grid(. ~ cyl)  # Miles per Gallon separated by number of cylinders
```

![](week-4-visualize-exercises_files/figure-commonmark/Faceting%20Madness!-1.png)

``` r
# Makes one row, four columbs by cyl
q + facet_grid(drv ~ .)   # Miles per Gallon by Displacement separated by Drive Train type 
```

![](week-4-visualize-exercises_files/figure-commonmark/Faceting%20Madness!-2.png)

``` r
#  Makes three rows, one column by  drv
q + facet_grid(drv ~ cyl)  # Miles per Gallon by displacement and separated by number of cylinders and drive type
```

![](week-4-visualize-exercises_files/figure-commonmark/Faceting%20Madness!-3.png)

``` r
# Makes three rows by drv, four columns by cyl
q + facet_wrap(~ class)   # Miles per Gallon by number of cylinders separated by vehicle type
```

![](week-4-visualize-exercises_files/figure-commonmark/Faceting%20Madness!-4.png)

``` r
# Makes a graph for each value in class
```

## Your Turn 6

Make a bar chart `class` colored by `class`. Use the help page for
`geom_bar` to choose a “color” aesthetic for class.

``` r
ggplot(data = mpg) + 
  geom_bar(mapping = aes(x = class, 
                         fill = drv),
           position = position_dodge())  +
  labs(x = "Class of Vehicle",
       y = "Number of Vehicle in sample",
       fill = "Type of Drive") + 
  theme_bw()
```

![](week-4-visualize-exercises_files/figure-commonmark/Presentable%20Bar%20Plot-1.png)

## Quiz

What will this code do?

``` r
ggplot(mpg, aes(x = displ, y = hwy)) + 
  geom_point(aes(color = class)) +
  geom_smooth(color = "black",
              se = FALSE,
              method = "lm") + 
  scale_color_viridis_d()
```

    `geom_smooth()` using formula = 'y ~ x'

![](week-4-visualize-exercises_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
 ggsave("example.jpg",
        width = 6,
        height = 4
        )
```

    `geom_smooth()` using formula = 'y ~ x'

------------------------------------------------------------------------

# Take aways

You can use this starter code template to make thousands of graphs with
**ggplot2**.

``` r
ggplot(data = <DATA>) +
  <GEOM_FUNCTION>(mapping = aes(<MAPPINGS>))
```
