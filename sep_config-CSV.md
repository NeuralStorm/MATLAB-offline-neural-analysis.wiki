# Config (identical with Config.CSV)
The config file is a two column csv. Column one contains the variable name and column two contains its value. A config file needs to be present in every animal directory. The config csv needs to match the variable names listed in the table. The configuration file is loaded and stored in a struct using the import_config function.

Below you will find a table of the variables, the expected types, a brief description, where the variables are used, and when a variable is required. More information can be found within each function's wiki. An example CSV is posted below the table.
## Config CSV description
---
### Required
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



