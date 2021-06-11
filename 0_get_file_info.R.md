This script just reads in your data and pulls out filter and indicator information. You can then refer to these when applying the template code snippets, they also serve as a quick check that all the expected filters and indicators are present in your file.

***


### Reading in files
In step 1, you can enter your file paths into the ```fread()``` function to get R to read the data in.

```
# STEP 1: read in the data ------------------------------------------------
data <- fread("data/testing2.csv") #Your file path here
metadata <- fread("data/testing2.meta.csv") #Your metadata file path here
```

### Indicators

This snippet take your metadata file, filters for Indicators, and pulls out their corresponding column names.
```
indicators <-  metadata %>% 
  filter(col_type == "Indicator") %>% 
  pull(col_name)
```

### Filters

This snippet take your data file, selects all columns that weren't identified as indicators in the last step, and pulls out their corresponding column names.
```
filters <- data %>% 
  select(-indicators) %>% 
  names()
```

### Publication-specific filters

This snippet take your metadata file, looks for Filters, and pulls out their corresponding column names.
```
publication_filters <- metadata %>% 
  filter(col_type == "Filter") %>% 
  select(col_name) %>% 
  pull(col_name)
```

### Distinct filter levels

This snippet takes your data, selects the publication-specific filters, and pulls out all the distinct levels within each filter. 
```
distinct_filter_groups <- data %>% 
  select(all_of(publication_filters)) %>% 
  distinct()
```