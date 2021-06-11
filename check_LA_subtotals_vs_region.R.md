This snippet checks that for the given indicator, the LA subtotals add up to the region total. This can easily be amended to check for different geographic levels, or even further amended to check different filter groups.

***

### Function overview
The function takes the argument "indicator", so you just need to define which indicator you want to test, and run the function, e.g.

```avg_spend_LA_region_check <- check_LA_region_totals("average_spend")```


### Function details
The first part of this function takes your data, filters for Regional-level info and selects the indicator you define, as well as the publication_filters defined in 0_get_file_info.R. It makes sure the indicator column is numeric, converting any suppressed cells to "0", then arranges the rows in a certain order.
```
 data_region <- data %>% 
    filter(geographic_level == "Regional") %>% 
    select(time_period,region_name,region_code,all_of(publication_filters),indicator) %>% 
    mutate(!!indicator := as.numeric(get(indicator))) %>% 
    arrange(time_period,region_code,get(publication_filters))
```

The next part of this function essentially recreates the region table up from the LA aggregations. Instead of just selecting the outputs, we have a ```group_by``` and ```summarise()``` step, which groups the data by all the columns apart from the defined indicator column, and summarises the LA-level data up to the regional total.

```
 data_la_aggregate <- data %>% 
    filter(geographic_level == "Local authority") %>% 
    select(time_period,region_name,region_code,all_of(publication_filters),indicator) %>% 
    group_by(across(-c(indicator))) %>% 
    summarise(!!indicator := sum(as.numeric(get(indicator),na.rm = TRUE))) %>% 
    arrange(time_period,region_code,get(publication_filters))
```
The final part of the function just pulls the two tables to compare them, and outputs any rows where the totals don't match. The if statement will print a line if you have no mismatches, or will print the table of mismatching rows if you do.

```
 compare <- setdiff(data_region,data_la_aggregate)

 if (nrow(compare) == 0) {
    paste0("* The LA subtotals for ", indicator, " match to the region totals")
  } else {
    DT::datatable(compare)
  }
```