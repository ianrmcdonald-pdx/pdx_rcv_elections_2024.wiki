# Counting *rank_1* ballots with *Dplyr* and *Tidyverse* {#overview}
irm 3/8/2026

Note: The name **Tidyverse** refers to a suite of modules with functionality extends and repackages the base R language. **Dplyr** is the name of the database module and sometimes you'll see the terms used interchangeably. The **Tidyverse** suite includes a graphics module **ggplot2**, a data import module **readr**, a date management module **lubridate**, and others. See [Tidyverse home page](https://tidyverse.org) for a complete listing and history.

Here, you'll see a function that takes a data frame using the raw source tables in the eight column format with a rank_1 column, eliminates overvotes and undervotes, and tallies the counts. I've included a couple of examples. The function returns another data frame.

You should see five source tables using this format: mayor_2024, council_d1_2024, council_d2_2024, council_d3_2024, and council_d4_2024.

This example demonstrates the grouping feature in dplyr. This features lets you apply a function to individual elements in the data frame. It's a basic database programming capability, which you'll recognize in any database tool you have run across.

```{r explain_counts_tidyverse}
library(tidyverse)

count_rank_1 <- function(table_name) {

  if(!("rank_1" %in% colnames(table_name))) 
      {
       return("No column named rank_1")
  }
  
  table_name |> 
    filter(!str_detect(rank_1, "\n")) |>  #eliminate overvotes
    filter(!str_detect(rank_1, "undervote")) |>  #eliminate undervotes

    group_by(rank_1) |> #group by candidate name
      count(sort = TRUE) |> #count and sort
    ungroup() 
    
}
```

This example runs the function for the mayoral race won by Keith Wilson.

```{r execute_function}

count_rank_1(mayor_2024)

```

This example runs the function for the district race electing Candace Avalos, Loretta Smith, and Jamie Dunphy

```{r execute_function_for_d1}
count_rank_1(council_d1_2024)
```

In this example, we filter the district 1 results by a particular precinct #1, which is officially named precinct 4607 in Multnomah County. The precinct reference table reports the official precinct name. In this example we use the base R pipe operator.

The pipe operator lets you executive statements in sequence, avoiding endless nesting within function statements.

Recall that the country translates precincts to a standard numeric format, because not all precincts are found in Multnomah County. A few of them are found in Washington and Clackamas counties.

```{r execute_function_for_d1_precinct 4607}
council_d1_2024 |> 
  filter(precinct == 1) |> 
  count_rank_1()
```
