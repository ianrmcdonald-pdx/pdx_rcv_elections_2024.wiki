# Working with stv()


# Using vote::stv() for District 4 Precincts

Friday 4/18/2026

Here is some more explanation for running ranked choice elections for
individual precincts in District 4.

We know the results of the entire district in 2024 elected Olivia Clark,
Mitch Green, and Eric Zimmerman. Ballots offered 30 candidates, and
voters could rank from one to six candidates.

The stv() funciton in the vote package can reproduce the 2024 results.
We will review the vote computation going forward. For now, use this
document to see how to run the code for specific precincts and gives
some explanation for the code you see in the process_cvr_files.R script.

The code snippets here show you how to generate the stv() objects, but
rerunning all of that code can take a long time, and I have provided the
results in the process_cvr_objects.RData file.

Counting votes in a ranked choice election isn’t straightforward and the
formula for the council races is especially hard. The biggest criticism
of this format is the problem of interpreting the results….who really
won? By how much?

There are a couple of ways to do this. First, who met the quota, and how
quickly did they meet it, as candidates are eliminated round by round.

When you look at the ballot table for district 4. You’ll see 77,332
valid ballots. Each ballot has a unique recordID, along with the
ballot’s precinct.

District 4 is divided into 29 precincts, and 25 of them have 50 or more
voters. I would concentrate the analyis on those 25 precincts. The
dataset gives you a code for the precinct, and not its official name;
the Precinct ID reference table translates those values for you, but you
won’t need those right away.

### Running the election for a single precinct

1.  **Extract the ballots for a single precinct from District 4’s raw
    data table.**

2.  **Run the compute_stv() function below from your extract.** The
    compute_stv() funciton is just a wrapper for the stv() function from
    the vote package. Compute_stv() prepares your extract for the stv()
    function, which has some formatting requirements.

3.  Create a finished data table with the summary() function from the
    vote package.

### Preliminaries

``` r
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.1.4     ✔ readr     2.1.5
    ✔ forcats   1.0.0     ✔ stringr   1.5.1
    ✔ ggplot2   3.5.2     ✔ tibble    3.2.1
    ✔ lubridate 1.9.4     ✔ tidyr     1.3.1
    ✔ purrr     1.0.4     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(vote)
```


    Attaching package: 'vote'

    The following object is masked from 'package:tibble':

        view

### Create a Precinct Reference table

``` r
precinct_reference <- read_csv("data/Precinct_ID_Reference.csv", 
                                show_col_types = FALSE) |> 
                      mutate(id_number = str_trim(id_number), 
                             precinct = str_trim(precinct)
                            )
```

### Build the raw data tables from public csv files

The read_pdx_file function creates a data table and eliminates records
with all undervotes between rank_1 and rank_6.

``` r
read_pdx_file <- function(pdx_csv_file) {
  
    read_csv(pdx_csv_file, show_col_types = FALSE) |> 
      select(recordID = "Record Id", precinct = Precinct, 
           rank_1 = "Rank 1",
           rank_2 = "Rank 2",
           rank_3 = "Rank 3",
           rank_4 = "Rank 4",
           rank_5 = "Rank 5",
           rank_6 = "Rank 6" ) |> 
          
           filter(!if_all(rank_1:rank_6, ~ .x == "undervote"))
}

mayor_2024 <- read_pdx_file("data/pdx_2024_mayor.csv")
council_d1_2024 <- read_pdx_file("data/pdx_2024_council_d1.csv")
council_d2_2024 <- read_pdx_file("data/pdx_2024_council_d2.csv")
council_d3_2024 <- read_pdx_file("data/pdx_2024_council_d3.csv")
council_d4_2024 <- read_pdx_file("data/pdx_2024_council_d4.csv")
```

### Build stv objects from the data tables

You’re welcome to run this code and see how to translate raw data into
tables that stv() can use. But I have already generated the preprocssed
tables and stv objects…this is just fyi for now.

Run this code block to generate the compute_stv function. Again, this function should
load automatically when you read the process_cvr_objects.RData file.

``` r
compute_stv <- function(office_inp, seats_num = 1, quota_const = TRUE) {
 
   office <- office_inp |> 
   
    pivot_longer(cols = !c(recordID, precinct), 
               names_to = "choice_num", values_to = "choice") |> 
    mutate(choice_num = as.numeric(str_sub(choice_num, -1, -1))) |> 
    filter(choice != "undervote") |> 
    filter(!str_detect(choice, "\n")) |> 
    
    group_by(recordID, precinct, choice) |> 
      slice_min(choice_num, with_ties = FALSE) |> 
    ungroup() |> 
    
    group_by(recordID, precinct) |> 
      mutate(choice_num = rank(choice_num)) |> 
    ungroup()


  office <- office |> 
    pivot_wider(id_cols = c("recordID", "precinct"),
              names_from = choice,
              values_from = choice_num) 

  office  |> 
    select(!c(recordID, precinct)) |> 
    vote::stv(nseats=seats_num, 
              constant.quota = quota_const, 
              quiet=TRUE,
              eps = 1)

}
```

Don’t run this code block. The objects you see here are already
available from process_cvr_objects.RData

``` r
# Sys.time()
#   mayor_stv <- compute_stv(mayor_2024, seats_num = 1, quota_const = FALSE)
#   council_d1_stv <- compute_stv(council_d1_2024, seats_num = 3, quota_const = TRUE)
#   council_d2_stv <- compute_stv(council_d2_2024, seats_num = 3, quota_const = TRUE)
#   council_d3_stv <- compute_stv(council_d3_2024, seats_num = 3, quota_const = TRUE)
#   council_d4_stv <- compute_stv(council_d4_2024, seats_num = 3, quota_const = TRUE)
# Sys.time()  
```

### Generate the summary tables from the stv objects

These summary tables show you the results of the actual election,
regenerating the results published by the city after the election,.

**Examine the data table summary_countil_d4.** You see observations (row
names) for each candidate, and columns representing vote totals for
rounds, and the number of votes transferred between candidates as they
are eliminated or elected.

### Identify the precinct ID’s in District 4

The table d4_precincts gives you precinctID’s and ballot counts.

``` r
d4_precincts <- council_d4_2024 |> 
  count(precinct)
```

### Example of a stv object for a single precinct

In this case, we generate an stv object for precinctID 37, which has
over 6000 ballots. If you looked up precinctID 37 on the reference
table, you would see the official precinct name is 2806 (Multnomah
County).

``` r
  council_d4_stv_precinctID_37 <- council_d4_2024 |> 
    filter(precinct == 37) |> 
    compute_stv(seats_num = 3, quota_const = FALSE)
    
  precinct_37_summary <- summary(council_d4_stv_precinctID_37)
  complete.ranking(council_d4_stv_precinctID_37)
```
The output of complete.ranking looks like this.  Notice that it doesn't give you any vote totals, which you'll see in the data table generated by summary(),

       Rank            Candidate Elected
    1     1         Olivia Clark       x
    2     2          Mitch Green       x
    3     3           Eli Arnold       x
    4     4         Sarah Silkie        
    5     5       Eric Zimmerman        
    6     6          Chad Lykins        
    7     7         Lisa Freeman        
    8     8        Bob Weinstein        
    9     9           Moses Ross        
    10   10      Kevin Goldsmith        
    11   11        Andra Vltavin        
    12   12          Ben Hufford        
    13   13           Tony Morse        
    14   14          Chloe Mason        
    15   15         Bob Callahan        
    16   16       Stanley Penkin        
    17   17           John Toran        
    18   18    Ciatta R Thompson        
    19   19          Chris Henry        
    20   20        Mike DiNapoli        
    21   21        Raquel Coyote        
    22   22  Joseph (Joe) Alfone        
    23   23      Michael Trimble        
    24   24          Kelly Doyle        
    25   25       Brandon Farley        
    26   26 Uncertified Write In        
    27   27     John J Goldsmith        
    28   28      Patrick Cashman        
    29   29        Tony Schwartz        
    30   30            Lee Odell        
    31   31         Write-in-129        
    32   32  L Christopher Regis        
    33   33         Write-in-130        
    34   34         Write-in-131        
