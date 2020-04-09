# Purpose
To determine if a response is significant or not and if the response is significant, to give the first, last, and peak latencies, response magnitude, peak magnitude, and other measures of interest about the response.

# Algorithm
```m
for each region:
  for each event:
    for each neuron:
      %% Grab PSTH, smooth, and split into baseline and response
      psth = psth_struct.(region).(event).(neuron).psth
      psth = smooth(psth, span) % moving average filter
      [pre_psth, post_psth] = split_psth
      baseline_psth = pre_psth(pre_start:pre_end)
      response_psth = post_psth(post_start:post_end)

      %% Determine threshold and find bins above threshold in response
      threshold = mean(baseline_psth) + (threshold scale * std(baseline_psth))
      suprathreshold_bins = find(response_psth > threshold)
      %% Check if suprathreshold bins >= # consecutive bins
      is_consecutive = consecutive_check(suprathreshold_bins, min_consec_bins)
      if is_consecutive
        %% 0 = no stats check, 1 = paired t test, 2 = ks test on baseline and response
        if sig_check == 0
            is_sig = true
        elseif sig_check == 1
            [is_sig, p_val] = ttest2(baseline_psth, response_psth)
        elseif sig_check == 2
            [is_sig, p_val] = kstest2(baseline_psth, response_psth)
      if is_sig
        avg_bfr = mean(baseline_psth)
        bfr_std = std(baseline_psth)
        fl = suprathreshold_bins(1) * bin_size
        ll = suprathreshold_bins(end) * bin_size
        pl = max(suprathreshold_bins) * bin_size
        peak = max(suprathreshold_bins)
        corrected_peak = peak - avg_bfr
        rm = sum(response_psth(first_bin:last_bin))
        corrected_rm = rm - avg_bfr
        duration = fl - ll
```  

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