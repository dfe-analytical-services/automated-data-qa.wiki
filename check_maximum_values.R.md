This snippet outputs the maximum values for all your indicators and time periods. You can use the outputs to see if the maximum values are in line with what you are expecting/what they have been for previous time periods.

***

### Function overview
The function uses a for loop, based on the indicators defined in 0_get_file_info.R. This means it's telling R to go through every single indicator in your list of indicators, and apply the function to it.

```for (indicator in all_of(indicators))```


### Function details
The first part of this snippet creates an empty data frame that we will fill in 
```
maximum_results<-data.frame(filters) %>% 
  rbind("Indicator") %>% 
  rbind("Maximum") %>% 
  t() %>% 
  row_to_names(row_number = 1) %>% 
  as.data.frame()
```

In the function itself, we just take the data and filter it by a specified geographic level - it's set to National but you can change it as you wish. The code then groups the data by time period, and calculates the maximum for the indicator. The ```gather()``` call at the end of the code just pivots the data into a narrow format, so R can paste it into the empty data frame. 

The final line of code tells R to paste the results into the data frame, so when R loops through the list of indicators, the final output is a table of time periods, indicators and their maximum values.

```
   max_group <- data %>% 
    filter(geographic_level == "National") %>% #Set geographic level here if you want to change to region/LA
    group_by(time_period) %>% 
    mutate(!!indicator := as.numeric(get(indicator))) %>% 
    filter(get(indicator) == max(get(indicator),na.rm=TRUE)) %>% 
    select(all_of(filters),indicator) %>% 
    gather(indicator, "Maximum",-all_of(filters))
  
  maximum_results <- maximum_results %>%  rbind(max_group)
```
