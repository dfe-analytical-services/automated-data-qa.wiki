This function creates an interactive plotly scatterplot comparing data between two defined time periods, with dropdowns for different filter options. It can be a handy way to spot large year-on-year changes, as well as picking out trends and giving you a better picture of the whole story. These interactive plotly plots can be knitted directly into RMarkdown html reports too, handy if you are sharing with stakeholders that want to gave more reassurance of the quality of your data.

***

### Function overview
The function takes your data, indicator choice, filter definitions, the filter that you want dropdowns for, and choice of time periods to compare as arguments, groups them by region and plots them at local-authority level, with the two different time periods on the x and y axes. To apply the function, you just need to define the arguments in the right order inside the ```create_dropdown_plot_LA()``` function, for example:

```
create_dropdown_plot_LA(data,
                        indicator = "average_spend",
                        filter_definition = "school_type == 'State funded'",
                        filter_dropdown_choice = "gender",
                        time_x = "2021",
                        time_y = "2020")
```

### Function details

The function first prepares the data in the right format (with the two time periods as separate columns next to each other, populated with the indicator values). It filters for LA=level data, then selects the relevant columns (publication_filters is pulled directly from 0_get_file_info.R). It casts the indicator columns as numeric, converting any suppressed cells to NA, then pivots the data into wide format so that the time periods become columns. It then applies the filters you defined in ```filter_definition```.

```
data_prep_example <- data %>%
  filter(geographic_level == "Local authority") %>%
  select(time_period,region_name,la_name,all_of(publication_filters),indicator) %>%
  mutate(!!indicator := as.numeric(get(indicator))) %>%
  spread(time_period,indicator) %>%
  filter(eval(parse(text=filter_definition)))
  
```
Similarly to the normal scatter plot code, the second part of the function takes the reshaped data and creates the plotly scatter plot. It sets the axes based on the time periods you defined earlier, and groups the data by region. It then creates a label for each point in the chart, so when you hover over it, you know what indicator it's showing, for which LA and the exact value for both time periods. The ```transforms``` step tells R to loop through the different variables in the ```filter_dropdown_choice``` you provided, and filter the data depending on which variable is selected in the dropdown. The final ```layout()``` call neatens the x and y axes labels, and the ```update_menus``` chunk creates the dropdowns that you see in the final output

```
 data_prep_example %>%
  plot_ly(
    type = 'scatter',
    x = ~ get(time_x),
    y = ~ get(time_y),
    color = ~region_name,
    text = ~paste("Indicator:", indicator , "<br>LA: ", la_name, '<br>', time_x, ":", get(time_x),'<br>', time_y, ":", get(time_y)),
    hoverinfo = 'text',
    mode = 'markers',
    #Need to define your filters here
    transforms = list(
      list(
        type = 'filter',
        target = ~get(filter_dropdown_choice),
        operation = '=',
        value = eval(parse(text = paste0("unique(data_prep_example$", filter_dropdown_choice, ")[1]")))
       ))) %>%
  layout(
    xaxis = list(title = time_x),
    yaxis = list(title = time_y),
    #Then define again down here
    updatemenus = list(
      list(
        y = 800,
        type = 'dropdown',
        active = 0,
        buttons = apply(as.data.frame(eval(parse(text = paste0("unique(data_prep_example$", filter_dropdown_choice,")")))), 1,
                        function(x) list(method = 'restyle',args = list('transforms[0].value',x),label = x)))
      
    )
  )

```
