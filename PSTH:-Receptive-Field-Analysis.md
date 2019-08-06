# Purpose
To determine if a response is significant or not and if the response is significant, to give the first, last, and peak latencies, response magnitude, peak magnitude, and other measures of interest about the response.

# Algorithm
```m
For each region:
  For each event:
    For each spike set:
      smooth_pre_psth = smooth(pre_psth)
      smooth_post_psth = smooth(post_psth)
      threshold = avg(smooth_pre_psth) + threshold scale * std(smooth_pre_psth)
      % Check to make sure there are enough consecutive bins above threshold in post time psth
      is_consecutive = consecutive_check(smooth_post_psth, threshold, # consecutive bins)
      if is_consecutive
        % 0 = no stats check, 1 = paired t test, 2 = ks test on pre and post psth
        is_sig = significance check 
      if is_sig
        background firing rate = mean(pre time psth)
        background std = std(pre time psth)
        calculate receptive field(post time psth)
```  
Note that in order to determine a significant response, a smoothed PSTH is used, but all of the analysis measures that are ultimately reported use the unsmoothed PSTH.

# Input

* labeled_neurons: Struct with fields for each region in the dataset. The units are organized by regions and the raw information for the region units is stored in a cell array for each region.   

* event_struct: Struct with the following fields:
  * all_events: total events x 1 cell array
    * Column 1: Event string
    * Column 2: total event trials X 1 double array of chronological event timestamps
  * region_name(s): region name is determined by the label_neurons.m function which reads and labels channels based on the labels csv file. This region field is a nested struct with the following fields:  
    * relative_response: Matrix with dimension: trials x (neurons * total bins)
    * event_label: Nested struct with the following fields:
      * relative response: Matrix with dimension: event trials x (neurons * total bins)
      * norm_pre_time_activity:
      * norm_post_time_activity:
* bin_size: bin size used in PSTH
* threshold_scale: # of stds to scale background firing rate
* sig_check: int where 0 = no stats check, 1 = paired t test, 2 = ks test on pre and post psth
* sig_bins: int to check for # of consecutive bins in post time psth above threshold
* span: int that specifies # of bins to smooth in a sliding window average
* analysis_column_names:  
```m
analysis_column_names = {'region', 'channel', 'event', 'significant', ...
  'background_rate', 'background_std', 'threshold', 'first_latency', 'last_latency', 'duration', ...
  'peak_latency', 'peak_response', 'corrected_peak', 'response_magnitude', 'corrected_response_magnitude', ...
  'total_sig_events', 'principal_event', 'norm_magnitude', 'notes'};
```

# Output
## CSV File
When the receptive field analysis is ran from the batch_rec_field function, a CSV file will be created and appended to with the information of all animals in the dataset ran by the batch analysis. The column headers are:   
```
animal, group, date, record_session, pre_time, post_time, bin_size, sig_check, sig_bins, span, threshold_scale, region, channel, event, significant, background_rate, background_std, threshold, first_latency, last_latency, duration, peak_latency, peak_response, corrected_peak, response_magnitude, corrected_response_magnitude, total_sig_events, principal_event, norm_magnitude, notes
```
## Matfile Output