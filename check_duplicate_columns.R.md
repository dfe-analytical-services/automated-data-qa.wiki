This snippet checks to make sure you haven't accidentally included a duplicate column under a different name.

***
### Snippet overview
This code takes your data, and selects only indicator columns. It flips the data so columns become rows, then runs the ```get_dupes()``` function to check for duplicates. The final chunk is an if statement that prints a line to tell you if you have no duplicated columns, or tell you how many columns in your data are duplicated.

```
data %>% 
  select(-filters) %>% 
  t() %>% #flip the data round so cols become rows
  as.data.frame() %>% 
  get_dupes() %>% 
  distinct() %>% 
  summarise(dupe_count = sum(dupe_count))

duplicated_cols_line <- if(duplicated_cols %>% as.character()==0){
  "You have no duplicated columns"
} else {
  paste0("You have ", duplicated_cols %>% as.character(), " columns that match another column. Please review to see if this is correct.")
}
```