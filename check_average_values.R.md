This snippet outputs the averages for all your indicators and time periods. You can use the outputs to see if the averages are in line with what you are expecting/what they have been for previous time periods.

***

### Function overview
The function uses lapply to loop through a list and apply the function, based on the indicators defined in 0_get_file_info.R. This means it's telling R to go through every single indicator in your list of indicators, and apply the function to it.

``` average_results_list <- lapply(indicators get_averages)```


### Function details

In the function itself, we just take the data and filter it by a specified geographic level - it's set to National but you can change it as you wish. The code then groups the data by time period, and calculates the average for the indicator. The ```gather()``` call at the end of the code just pivots the data into a narrow format, so R can paste it into the empty data frame. 

```
  data %>% 
    dplyr::filter(geographic_level == "National") %>% #Set geographic level here if you want to change to region/LA
    dplyr::group_by(time_period) %>% 
    dplyr::mutate(!!indicator := as.numeric(get(indicator))) %>% 
    dplyr::mutate(!!indicator := mean(get(indicator),na.rm=TRUE)) %>% 
    dplyr::select(time_period,indicator) %>% 
    dplyr::distinct() %>% 
    tidyr::gather(indicator, "Average",-time_period)
```

After applying the function, the final line of code tells R to paste the results into the data frame, so when R loops through the list of indicators, the final output is a table of time periods, indicators and their averages.

```
average_results <- dplyr::bind_rows(average_results_list)
```