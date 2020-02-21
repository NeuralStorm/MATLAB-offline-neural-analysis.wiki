# Purpose
To set parameters used to parse files before the data enters the main analysis pipelines
---
## Required Parameters
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|ignore_animal|Boolean|Controls if current directory is skipped entirely|Top level, controls if directory is even looked at.|Yes|
|ignore_sessions|array|Looks at directory list and skips files with matching recording session num (see Getting Started for filename info|Top level, controls if file is even looked at.|Yes|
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
## Intan Continuous Parameters
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|paired_pulse|Boolean|Says if continuous file is paired pulse or not|Used to filter out repetitive event samples when recording is paired pulse|When parsing rhs/rhd continuous data|