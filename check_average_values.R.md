This snippet outputs the averages for all your indicators and time periods. You can use the outputs to see if the averages are in line with what you are expecting/what they have been for previous time periods.

***

### Function overview
The function uses a for loop, based on the indicators defined in 0_get_file_info.R. This means it's telling R to go through every single indicator in your list of indicators, and apply the function to it.

```for (indicator in all_of(indicators))```


### Function details
The first part of this snippet creates an empty data frame that we will fill in 
```
average_results<-data.frame(
  time_period = character(),
  Indicator = character(),
  Average= double())
```

In the function itself, we just take the data and filter it by a specified geographic level - it's set to National but you can change it as you wish. The code then groups the data by time period, and calculates the average for the indicator. The ```gather()``` call at the end of the code just pivots the data into a narrow format, so R can paste it into the empty data frame. 

The final line of code tells R to paste the results into the data frame, so when R loops through the list of indicators, the final output is a table of time periods, indicators and their averages.

```
   avg_group <- data %>% 
    filter(geographic_level == "National") %>% #Set geographic level here if you want to change to region/LA
    group_by(time_period) %>% 
    mutate(!!indicator := as.numeric(get(indicator))) %>% 
    mutate(!!indicator := mean(get(indicator),na.rm=TRUE)) %>% 
    select(time_period,indicator) %>% 
    distinct %>% 
    gather(indicator, "Average",-time_period)
  
  average_results <- average_results %>%  rbind(avg_group)
```
