# Purpose
The config file sets the parameters that are read in the continuous_main function and controls the analysis pipeline. It is stored as a CSV file, and is required by the program. Each row is for a given directory ( animal / subject) while the columns contain the values. The first row contains all of the variable names (aka the csv headers).

The config file needs to be present in the experiment directory along with the labels file. The configuration file is loaded and stored in a table using the import_config function.

Below you will find a table of the variables, the expected types, a brief description, and where the variables are used. More information can be found within each function's wiki. An example CSV is posted below the table.

# Filename convention
In order for the continuous_main to find the proper config file, it will look at the project directory files for a continuous_config.csv file. If there are more than one continuous_config.csv files, it will through an error since it cannot choose which file is the correct file to use.

ex: continuous_config.csv

# Config Example Layout
|dir_name|include_dir|include_sessions|filter_data|use_raw|notch_filt|notch_bandstop|notch_freq|notch_bandwidth|filt_type|filt_order|filt_freq|create_sep|trial_range|update_sep_trials|window_start|window_end|sep_analysis|baseline_window_start|baseline_window_end|standard_deviation_coefficient|early_response_start|early_response_end|late_response_start|late_response_end|make_sep_graphs|sub_rows|sub_cols|visible_plot|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|EXA001|1||1|0|1|0|60|10|bandpass|5|5 200|1||0|0.5|0.5|1|0.5|0.1|3|0.005|0.03|0.06|0.15|1|4|4|off|

# Config CSV description
## Global Parameters
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|dir_name|string|Dir to apply parameters to|Entire pipeline|
|include_dir|boolean|Controls if dir is analyzed|Entire pipeline|
|include_sessions|Matlab Numerical Array Syntax|Controls which sessions are analyzed|Entire Pipeline|
---
## Filter Parameters
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|filter_data|boolean|Controls if continuous data is filtered|filter_continuous|
|notch_filt|boolean|Controls if notch filter is used when filtering|filter_continuous|
|notch_freq|int|Frequency for notch filter|filter_continous|
|notch_bandwidth|int|Bandwidth for notch filter|filter_continuous|
|filt_type|String|Filter type: 'bandpass', 'high', 'low'| |
|filt_order|int|Filter order| |
|filt_freq|int|Frequency parameters for filter: one int for high / low, two ints for band| |
---
## SEP Parameters
### SEP Creation
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|use_raw|boolean|Controls if filtered or raw data is used for analysis|filter_continuous onward|
|create_sep|boolean|Controls if an SEP is created from the continuous data| |
|trial_range|int| | | 
|square_pulse|boolean| | |
|wanted_events|int| | |
|window_start|double|Defines the beginning of the SEP window pre-stimulus| | 
|window_end|double|Defines the end of the SEP window post-stimulus| | 

### SEP Analysis
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|sep_analysis|boolean|Controls if auto-analysis is performed on each SEP| |
|baseline_start|double|Defines the beginning of the time window from which baseline measures are taken (pre-stim)| | 
|baseline_end|double|Defines the end of the time window from which baseline measures are taken (pre-stim)| |
|threshold_scalar|double|Number of standard deviations added to the background average to generate a threshold| | 
|early_response_start|double|Start time of response window 1 (post-stim)| | 
|early_response_start|double|End time of response window 1 (post-stim)| | 
|late_response_start|double|Start time of response window 2 (post-stim)| | 
|late_response_end|double|End time of response window 2 (post-stim)| | 

### SEP Plotting
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|make_sep_graphs|boolean|Controls if SEP figures are generated| | 
|sub_rows|int|Defines the number of rows displayed in the subplot of SEPs| | 
|sub_cols|int|Defines the number of columns displayed in the subplot of SEPs| | 
|visible_plot|boolean|Controls if the plots are displayed during plot generation and saving| | 

---
## Spike Extraction
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|spike_extract_spikes|boolean|Controls if spikes are to be extracted from the continuous data| |
|spike_thresh|double|Number of standard deviations added to the average background to generate the threshold used for spike detection| | 
|spike_baseline_start|double|Start time of the background window used to generate an average background threshold for spike detection (pre-stim)| | 
|spike_baseline_end|double|End time of the background window used to generate an average background threshold for spike detection (pre-stim)| |