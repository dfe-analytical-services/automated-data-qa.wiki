This script shows how you can use the _profvis_ package to check for efficiencies in your code. In this example, we use the package to check which is faster, using a `for()` loop, or `lapply()`. For more information on interpreting _profvis_ profile outputs, please visit their [github page](https://rstudio.github.io/profvis/).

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
outputs this flame graph profile, which tells us:
* The code took 210 miliseconds to run
* The dplyr `bind_rows()` call was the most time-intensive part of the code, taking 70ms to run

![](https://user-images.githubusercontent.com/75032474/122749323-1c2b1180-d285-11eb-8cd4-fc88c4b90772.png)

When we run the equivalent to test the `for()` loop, we get this profile instead. If we click on the "data" tab, this tells us:
* The code took 310 miliseconds to run
* The rbind() call was the most time-intensive part of the code, taking 120ms to run
![](https://user-images.githubusercontent.com/75032474/122750939-0dddf500-d287-11eb-9087-82cb66bd0eb1.png)

Taken together, we can see that using `lapply()` is more efficient than using the `for()` loop. We can also see that `bind_rows()` is taking the most time, and look for further efficiencies here to improve our code. 