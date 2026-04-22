I created a map (with code) that shows the precincts, with the two digit precinct id's found in the CVR source tables.

Multnomah County publishes the CVR files, and they have come up with their own precinct identification scheme.  A handful of places outside Multnomah County are part of the City of Portland, which confounds the precinct naming scheme, so the CVR file tries to standardize it.  Arguably, they're adding confusion, but welcome to the world of data science.

I adopted the scheme you see in the data to the precinct map, seen here:

[Rplot01.pdf](https://github.com/user-attachments/files/26985152/Rplot01.pdf)

Excuse the lack of formatting for now...my hope is that you can see the precincts on the map and assess any clustering you might notice around the election results.  And the supporting code is available...if you're making progress, you can start to use the R mapping tools using the sf package as shown here.  

None of this shows you a detailed map of the city.  If you know Portland, you know that the area west of the Willamette River, historically are wealthier and includes downtown.  Most of District 4 covers the area west of the river, but not all of it.  We can overlay this map on a more detailed Portland map going forward. 

The edges of the map show precincts that are very small, and just include pieces of precincts outside Multnomah County (in Washington and Clackamas counties).  These small chunks of the district's periphery will have many fewer voters than the bigger precincts. 

Here's the code that generated the map in Rplot01.pdf:

```{r}
library(sf)
library(tidyverse)
library(ggmapinset)


vp <- read_sf("data/shapefiles/Voter_Precincts") |> 
  st_transform(4326) |> st_make_valid(.)
pccd <- read_sf("data/shapefiles/Portland_City_Council_Districts") |> 
  st_transform(4326) |> st_make_valid(.)

sf::sf_use_s2(FALSE)
vp |> ggplot() + geom_sf()
pccd_4 <- pccd |>  filter(DISTRICT == 4)  

pccd_4 |> ggplot() + geom_sf(fill = NA)

d4_map <- st_intersection(vp, pccd_4)

precinct_reference_rev <- precinct_reference |> 
  mutate(id_number = as.numeric(id_number)) |> 
  rename(precinct_ref = precinct)

d4_map |> 
  mutate(precinct_ref = case_when(
    COUNTY == "M" ~ as.character(PRECINCT),
    COUNTY == "W" ~ str_c("WASH-", as.character(PRECINCT)),
    COUNTY == "C" ~ str_c("CLACK-", as.character(PRECINCT)),
    .default = as.character(PRECINCT))
  ) |> 
left_join(precinct_reference_rev, join_by("precinct_ref")) |> 
  
ggplot() + geom_sf() +
  geom_sf_text(
    aes(label = id_number),
    size = 2,
    color = "blue"
  ) +
  coord_sf(datum = NA) +

  theme(axis.title = element_blank())

```