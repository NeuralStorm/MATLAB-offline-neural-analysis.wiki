# The config file controls the parameters passed into the main functions to control the analysis pipeline. Each row is for a given directory while the columns contain the values. The first row contains all of the parameter names (aka the csv headers).
## Layout of all parameters
|dir_name|include_dir|include_sessions|filter_data|use_raw|notch_filt|notch_bandstop|notch_freq|notch_bandwidth|filt_type|filt_order|filt_freq|create_sep|trial_range|update_sep_trials|window_start|window_end|sep_analysis|baseline_window_start|baseline_window_end|standard_deviation_coefficient|early_response_start|early_response_end|late_response_start|late_response_end|make_sep_graphs|sub_rows|sub_cols|visible_plot|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|EXA001|1||1|0|1|0|60|10|bandpass|5|5 200|1||0|0.5|0.5|1|0.5|0.1|3|0.005|0.03|0.06|0.15|1|4|4|off|

## Parameter Description
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|dir_name|string|Dir to apply parameters to|Entire pipeline|
|include_dir|boolean|Controls if dir is analyzed|Entire pipeline|
|include_sessions|Matlab Numerical Array Syntax|Controls which sessions are analyzed|Entire Pipeline|
|filter_data|boolean|Controls if continuous data is filtered|filter_continuous|
|use_raw|boolean|Controls if filtered or raw data is used for analysis|filter_continuous onward|
|notch_filt|boolean|Controls if notch filter is used when filtering|filter_continuous|
|notch_bandstop|boolean|Controls if bandstop is used when doing notch filter|filter_continuous|
|notch_freq|int|Frequency for notch filter|filter_continous|
