This code snippet ignores filters and simply checks to see if any of your rows are duplicate. It might be fine, but worth investigating to double check that these haven't been accidentally included in your data.

***

### Snippet overview
First the code takes your data, then only selects indicator columns. It then runs the ```get_dupes()``` function, which returns any rows that are duplicated. 

```
data %>% 
  select(-filters) %>% 
  get_dupes() %>% 
  distinct()
```