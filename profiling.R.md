This script shows how you can use the _profvis_ package to check for efficiencies in your code. In this example, we use the package to check which is faster, using a `for()` loop, or `lapply()`.

***

### Using profvis

The profvis function takes any lines of code you put inside of the curly brackets and visualises how long it takes to run.

For example, running the below, testing for the speed of `lapply()` to get averages for a list of indicators...
```
profvis({
  get_averages <- function(indicator) {
    
    data %>% 
      dplyr::filter(geographic_level == "National") %>% #Set geographic level here if you want to change to region/LA
      dplyr::group_by(time_period) %>% 
      dplyr::mutate(!!indicator := as.numeric(get(indicator))) %>% 
      dplyr::mutate(!!indicator := mean(get(indicator),na.rm=TRUE)) %>% 
      dplyr::select(time_period,indicator) %>% 
      dplyr::distinct() %>% 
      tidyr::gather(indicator, "Average",-time_period)
  }
  
  #Get list of outputs
  average_results_list <- lapply(indicators,get_averages)
  
  #Create dataframe from outputs
  average_results<- dplyr::bind_rows(average_results_list)
})
```

outputs this profile:


