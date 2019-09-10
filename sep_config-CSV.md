# Config 
(the description is identical with Config CSV)
The config file is a two-column csv. Column one contains the variable name and column two contains its value. A config file needs to be present in every animal directory. The config csv needs to match the variable names listed in the table. The configuration file is loaded and stored in a struct using the import_config function.

Below you will find a table of the variables, the expected types, a brief description, where the variables are used, and when a variable is required. More information can be found within each function's wiki. An example CSV is posted below the table.
## Config CSV description
---
### Required
Attention: If you want to use the lowpass/highpass/bandpass filter based on the notch-filtered data, please set the is_notch_filter as True at the same time. If is_notch_filter is false, lowpass/highpass/bandpass filter will use the board band data directly.

|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|ignore_animal|Boolean|Skip animal|Top level, controls if the animal is even looked at.|Yes|
|is_parse_files|Boolean|Controls if .rhd/.rhs files are parsed|Parser|Yes|
|is_notch_filter|Boolean|implement the notch filter|Filter|Yes|
|is_lowpass_filter|Boolean|implement the lowpass filter|Filter|Yes|
|is_highpass_filter|Boolean|implement the highpass filter|Filter|Yes|
|is_bandpass_filter|Boolean|implement the bandpass filter|Filter|Yes|
|is_sep_slicing|Boolean|silce out sep from board band data|Sep_slicing|Yes|
|is_sep_analysis|Boolean|analyze sep to find out useful information|Sep_analysis|Yes|
---
### Filter
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|use_notch_bandstop|Boolean|implement a more effective notch filter(not recommended)|Filter|when is_notch_filter is true|
|notch_filter_frequency|Int|the center frequency of the notch|Filter|when is_notch_filter is true|
|notch_filter_bandwidth|Int|the width of the notch|Filter|when is_notch_filter is true|
|lowpass_filter_order|Int|the order of lowpass filter|Filter|when is_lowpass_filter is true|
|lowpass_filter_fc|Int|the cutoff frequency of lowpass filter|Filter|when is_lowpass_filter is true|
|highpass_filter_order|Int|the order of highpass filter|Filter|when is_highpass_filter is true|
|highpass_filter_fc|Int|the cutoff frequency of highpass filter|Filter|when is_highpass_filter is true|
|bandpass_filter_order|Int|the order of bandpass filter|Filter|when is_bandpass_filter is true|
|bandpass_filter_low_fc|Int|the low cutoff frequency of bandpass filter|Filter|when is_bandpass_filter is true|
|bandpass_filter_high_fc|Int|the high cutoff frequency of bandpass filter|Filter|when is_bandpass_filter is true|
---
### Sep_slicing
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|start_window|Int|the start time of the entire window for sep|Sep_slicing|when is_sep_slicing is true|
|end_window|Int|the end time of the entire window for sep|Sep_slicing|when is_sep_slicing is true|
---
### Sep_analysis
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|baseline_start_window|Int|the start time of the background window for sep|Sep_analysis|when is_sep_analysis is true|
|baseline_end_window|Int|the end time of the background window for sep|Sep_analysis|when is_sep_analysis is true|
|standard_deviation_coefficient|Int|standard deviation coefficient to determine the threshold based on background noises|Sep_analysis|when is_sep_analysis is true|
|early_start|Int|the start time of the early window for sep|Sep_analysis|when is_sep_analysis is true|
|early_end|Int|the end time of the early window for sep|Sep_analysis|when is_sep_analysis is true|
|late_start|Int|the start time of the late window for sep|Sep_analysis|when is_sep_analysis is true|
|late_end|Int|the end time of the late window for sep|Sep_analysis|when is_sep_analysis is true|



