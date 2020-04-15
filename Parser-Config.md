# Purpose
The config file sets the parameters that are read in the parser_main function and controls the analysis pipeline. Each row is for a given directory while the columns contain the values. The first row contains all of the parameter names (aka the csv headers).

The config file needs to be present in the project directory along with the labels file. The configuration file is loaded and stored in a table using the import_config function.

Below you will find a table of the variables, the expected types, a brief description, and where the variables are used. More information can be found within each function's wiki. An example CSV is posted below the table.

# Filename convention
In order for the continuous_main to find the proper config file, it will look at the project directory files for a parser_config.csv file. If there are more than one parser_config.csv files, it will through an error since it cannot choose which file is the correct file to use.

ex: parser_config.csv

# Layout of all parameters
|dir_name|include_dir|include_sessions|recording_type|total_events|total_trials|trial_lower_bound|is_non_strobed_and_strobed|process_unsorted|event_map|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
---
## Required Parameters
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|dir_name|String|Name of directory for parameters|Entire pipeline|
|include_dir|Boolean|Controls if dir is analyzed|Entire pipeline|
|include_sessions|Numeric array|Controls which recording sessions are analyzed. If empty, it takes all files|Entire pipeline|
|recording_type|String|Description of data type (spike vs continuous)|Used to control parsing the file for the correct types of data|Yes|
## Plexon Spike Parameters
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|total_trials|Int|Total trials for each event|parser|When parsing plx/pl2 spike data|
|trial_lower_bound|Int|Lower limit of expected trials for each event|parser, format Psth|When parsing plx/pl2 spike data|
|total_events|Int|How many events are there|parser|When parsing plx/pl2 spike data|
|is_non_strobed_and_strobed|Boolean|Recordings is a mix of strobed and non strobed|parser|When parsing plx/pl2 spike data|
|event_map|Array of ints|Maps strobed to non strobed. Can be left empty|parser|When parsing plx/pl2 spike data|
---