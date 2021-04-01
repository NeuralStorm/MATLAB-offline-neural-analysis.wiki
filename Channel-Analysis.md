# Purpose
To determine how each channel is contributing to the population (region) classification.

* This is only done on regions and not on channel classification
* WE ARE ONLY DOING DROPPING

# Types of Channel Analysis
Dropping|Sort Order|Possible Parameter value|
|:------:|:---:|:----------------------:|
RANDOM|N/A|`drop_rand`|
channel classifier info|max->min (MI)|`drop_info`|
channel corrected info|max->min (corrected MI)|`drop_corrected_info`|
channel performance|max->min (% correct)|`drop_perf`|
IF PC/IC: % variance|max->min (% var)|`drop_var`|

proposed config name: `drop_method`     
