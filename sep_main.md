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
* In the section, the entire board band data is sliced out into SEP around the stimulus time. And then get the averaged SEP for every channel(attention: the board band data to be processed should be the data after bandpass filter).
### Input
* animal name
* filter_path
* config.start_window and config.end_window: the entire window of sep. e.g. A window from -500ms to 500ms can be set as 0.5 for start_window and 0.5 for end_window in the config file.
* bandpass_filtered_map, board_dig_in_data, sample_rate
### Algorithm
```m
for i = 1:num_channels        
    disp(['Channel ', int2str(i), '...']);
    temp_row = [];
    temp_sep = [];
    mean_sep = [];   
    for x = 1:length(stim_ts)  
        first_sample = stim_ts(x) + (sample_rate * window(1));  
        last_sample = stim_ts(x) + (sample_rate * window(2)); 
        temp_row = [];
        for y = first_sample:last_sample  
            temp_row = [temp_row, amp_sig(i, y)];
        end    
        temp_sep = [temp_row; temp_sep];
    end
    mean_sep = mean(temp_sep);
    final_sep = [final_sep; mean_sep];
end
```
### Output
* sep_l2h_map: Averaged sep for each channel. The first column is the channel name. The second column is the sep data.
* sep_window: the entire window of sep
## Sep_analysis
### Instruction
* In this section, analysis is done to extract useful information from sep data. The analysis consists of calculating the threshold according to the background noise, finding the negative and positive peaks(and also latency) inside the early window and late window.
### Input
* animal_name
* parsed_path
* sep_slicing_path
* config parameters: config.baseline_start_window, config.baseline_end_window, config.standard_deviation_coefficient, config.early_start, config.early_end, config.late_start, config.late_end
### Output
* sep_analysis_results： A struct including 34 fields for all channels. The fields are as following:
* animal_id: animal name
* channel_name
* sep_window: the entire window of sep
* early_window: the range of the first window after stimulus time
* late_window: the range of the second window after stimulus time
* sep_sliced_data: an array consisting of sep data points for one channel
* neg_peak1, neg_peak1_latency: the value and latency of negative peak in the early window (if there is no value below the * neg threshold, this value would be NaN).
* pos_peak1, pos_peak1_latency: the value and latency of positive peak in the early window (if there is no value above the * pos threshold, this value would be NaN).
* sig_early: If neg_peak1 or pos_peak1 is valid, this value will be 1, otherwise 0.
* neg_peak2, neg_peak2_latency: the value and latency of negative peak in the late window (if there is no value below the * neg threshold, this value would be NaN).
* pos_peak2, pos_peak2_latency: the value and latency of positive peak in the late window (if there is no value above the * pos threshold, this value would be NaN).
* sig_late: If neg_peak2 or pos_peak2 is valid, this value will be 1, otherwise 0.
* pos_peak3, pos_peak3_latency, neg_peak3, neg_peak3_latency: extra peaks that can be added manually in the gui (the default value is NaN)
* sig_response: If sig_early or sig_late is valid, this value will be 1, otherwise 0.
* background: the averaged value for data in the background window
* background_sd: the standard value for data in the background window
* posthresh: threshold for positive value to judge the significance
* negthresh: threshold for negative value to judge the significance 
* file_name: file name of the loaded file
### Notes
* Attention: file_name is extracted from the file in the parsed_path.