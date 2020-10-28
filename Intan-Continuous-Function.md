# General Purpose
The parser_main function calls the appropriate parsing functions according to the file types present in the raw folders. If those files are Intan rhd or rhs files, the rh_parser function will be called. For general parsing and use of the subsequent codebase functions, only the parser_main function should be run by the user. The rh_parser function should not be run separately. 

This page should only be used as a reference for what the rh_parser extracts from rhs or rhd files and what it saves in the parsed mat files. 

# Extracted Data
## RHD / RHS Files
| Variable| Description |
| --- | ----------- |
|amplifier_channels|Neural Channels metadata (names / ports / order / impedance measurements)|
|amplifier_data|Neural Channels Data|
|board_(adc/dac)_channels|Analog Channels metadata|
|board_(adc/dac)_data|Analog Channels Data|
|board_dig_in_data|Digital Channels Data|
|t_amplifier / t|Time array (time stamp for every sample)|
|sample_rate|Sample Rate|

# Parsed Data
## MAT Files
**analog_input_map:**

Nx2 cell array where N is the number of analog channels in the file. The first column should be a string with each analog channel name. The second column should contain the analog channel data (1 x M array, where M is the number of samples). 
|channel name|channel data|
| --- | ----------- |
|'ANALOG-OUT-1'|1x417714784|
|...|...|
|'ANALOG-OUT-N'|1x417714784|

**board_dig_in_data**

NxM double array where N is the number of digital channels and M is the number of samples. Digital input channel 1 corresponds to the first row, etc. This variable is not manipulated in any way from the variable extracted from the rhd/rhs file. 

**event_samples**

A 1x1 structure with N fields, where N corresponds to the number of events in the recording. This variable stores the event time stamps (in samples, not time) as a AxB double array, where A is the number of timestamps extracted per event trial, and B is the number of event trials. For example, if events are recorded as square pulses, two timestamps will be extracted per event trial, one for the down-to-up phase, and one for the up-to-down phase. 

|event name (Field)|event timestamps (Value)|
| --- | ----------- |
|event_1|2x100 double|
|...|...|
|event_N|2x100 double|

**filename_meta**

A 1x1 structure with 7 fields, including metadata about the recording. This metadata is extracted from the filename. 

|metadata variable (Field)|data (Value)|
| --- | ----------- |
|filename|'CSM010_NoEx_0-L-FL-050-035_097_191105_184746'|
|animal_id|'CSM010'|
|experimental_group|'NoEx'|
|experimental_condition|'0-L-FL-050-035'|
|session_num|97|
|session_date|191105|
|optional_info|'184746'|

**labeled_data**

A 1x1 structure with N fields, where N corresponds to the number of regions defined in the labels file. The values in the structure contain an Mx8 table where M corresponds to the number of channels / neurons within the region. Refer to the [labels page](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Labels-CSV) for details about what is contained within this table. 

|region (Field)|labels table (Value)|
| --- | ----------- |
|motor_ctx|32x8 table|
|sensory_ctx|32x8 table|

**sample_rate**

An integer of the sample rate of the recording. This variable is unmodified from the variable extracted from the rhd/rhs file. 

**t_amplifier**

A 1xN array where N is the number of samples. This variable contains a timestamp (in milliseconds) for every sample in the recording. This variable is unmodified from the variable extracted from the rhd/rhs file. 

