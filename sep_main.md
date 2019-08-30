# Purpose
This is the main function that transforms the raw data to sep data and give the analysis results. It includes the parser, filter, slicing, and analysis section. Below you can find the function of every part and parameters that you can set in the config file.
# Function introduction
## Parser
### Instruction
* The function of the parser is to extract key information from .rhd and .rhs file. It will detect the file type and choose the corresponding parsing function.
* To begin the processing, a data structure like the example layout in "Getting started" must be followed.
* Parsing depends on the reading function from Intan company (read_Intan_RHD2000_file.m and read_Intan_RHS2000_file.m).
### Input
* animal_name
* animal_path
* rhd/rhs file
### Output
* board_band_map: Cell type. The first column is the channel name. The second column is the complete board band data of this channel.
* board_adda_map: Cell type. The first column is the channel name. The second column is the ad/da data (ad for rhd. file and da rhs. file).
* board_dig_in_data: This contains the stimulus information during the whole recording.
* t_amplifier: timestamp
* sample_rate: sample_rate
* parsed_path: the path where the parsed mat. files are saved

## Filter
### Instruction
* The function of the filter here is to filter out the noises. It includes the lowpass filter, highpass filter, and bandpass filter.
* If the notch_filter is set as true in the config file, lowpass/highpass/bandpass filter will use the notch filtered data. Or they will use the parsed data (without a notch).
### Input
* animal_name
* parsed_path
* config: is_notch_filter, is_lowpass_filter, is_highpass_filter, is_bandpass_filter, notch_filter_frequency, notch_filter_bandwidth, use_notch_bandstop, lowpass_filter_order, lowpass_filter_fc, highpass_filter_order, highpass_filter_fc, bandpass_filter_order, bandpass_filter_low_fc, bandpass_filter_high_fc
### Output
* The results of all filters will be saved in one mat. file. This file will only include the filter data that is set true in the config file.
* board_dig_in_data
* sample_rate
* notch_filtered_map: The first column is the channel name. The second column is the notch filtered board band data.
* lowpass_filtered_map: The first column is the channel name. The second column is lowpass filtered data.
* highpass_filtered_map: The first column is the channel name. The second column is highpass filtered data.
* bandpass_filtered_map: The first column is the channel name. The second column is bandpass filtered data.
### Notes
* 'use_notch_bandstop' in the config file means a more effective notch filter. But it always takes much more time to be finished.
* If there is 'notch_filtered_map' in the output file, it means lowpass_filtered_map/highpass_filtered_map/bandpass_filtered_map is produced based on the notch filtered data. If there is no 'notch_filtered_map' in the output file, it means lowpass_filtered_map/highpass_filtered_map/bandpass_filtered_map is produced directly based on the parsed data.
## Sep_slicing
### Instruction
* In the section, the entire board band data is sliced out into SEP around the stimulus time. And then get the averaged SEP for every channel.
### Input
* animal name
* filter_path
* config.start_window and config.end_window: the entire window of sep. e.g. A window from -500ms to 500ms can be set as 0.5 for start_window and 0.5 for end_window in the config file.