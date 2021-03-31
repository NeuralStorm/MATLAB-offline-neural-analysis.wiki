# Purpose
To determine how each channel is contributing to the population (region) classification.

# Types of Component Analysis
|Adding|Dropping|Order|Possible Parameter value|
|:----:|:------:|:---:|:----------------------:|
|RANDOM|RANDOM|N/A|`add_rand`, `drop_rand`|
|channel classifier info|channel classifier info|min/max|`add_min_info`, `drop_min_info`, `add_max_info`, `drop_max_info`|
|channel corrected info|channel corrected info|min/max|`add_min_corrected_info`, `drop_min_corrected_info`, `add_max_corrected_info`, `drop_max_corrected_info`|`add_min_perf`, `drop_min_perf`, `add_max_perf`, `drop_max_perf`|
|channel performance|channel performance|min/max|`add_min_perf`, `drop_min_perf`, `add_max_perf`, `drop_max_perf`|
|IF PC/IC: % variance|IF PC/IC: % variance|min/max|`add_min_var`, `drop_min_var`, `add_max_var`, `drop_max_var`|

proposed config name: `channel_order`     
