This code checks for extreme values when comparing data from year to year.

***

### Function overview

The function takes indicator, geographic level, the threshold to define an "extreme value", current time and comparison time as arguments. To apply the function, you just need to define this in the brackets inside of ```get_outliers()```, for example:

```get_outliers("average_spend","Local authority",thresh = 0.1,current_time = "2021",time_compare = "2020")```

### Function details

The function first takes the data and filters it by the defined geographic level, and groups the data by the time period. It then selects all the filter columns and the defined indicator column, and pivots the data into a wide format. From there, the code creates two lookup values based on the comparison time (e.g. last year), setting what a "big" and "small" extreme value looks like, based on the defined threshold. It then flags if the data for the current time (e.g. this year) exceeds either threshold.

```
  data %>% 
    filter(geographic_level == geog_level) %>% 
    group_by(time_period) %>% 
    mutate(!!indicator := as.numeric(get(indicator))) %>% 
    select(all_of(filters),indicator) %>% 
    spread(time_period,indicator) %>% 
    mutate(thresh_indicator_big = get(time_compare) * (1+thresh),
           thresh_indicator_small = get(time_compare) * (1-thresh),
           flag_big = get(current_time) >= thresh_indicator_big,
           flag_small = get(current_time) <= thresh_indicator_small)}
```

The final part of the code snippet shows how you might use the flags to generate tables for above and below threshold data, which you can then explore further.
```
above_threshold <- avg_spend_outliers %>%  filter(flag_big == "TRUE")

below_threshold<- avg_spend_outliers %>%  filter(flag_small == "TRUE")
```