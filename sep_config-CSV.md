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
### Parser
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|



