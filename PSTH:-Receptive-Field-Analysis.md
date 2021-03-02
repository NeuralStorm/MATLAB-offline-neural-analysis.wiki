# Purpose
The purpose of the PSTH Receptive Field Analysis is (1) To determine if a response is significant, and (2) If the response is significant, identify the first, last, and peak latencies, the response magnitude, peak magnitude, and other measures of interest about the response.

![Receptive Field Visualization](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/blob/master/images/psth_visualization.png)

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

      %% Statistical testing
      if is_consecutive
        %% 0 = no stats check, 1 = paired t test, 2 = ks test on baseline and response
        if sig_check == 0
            is_sig = true
        elseif sig_check == 1
            [is_sig, p_val] = ttest2(baseline_psth, response_psth)
        elseif sig_check == 2
            [is_sig, p_val] = kstest2(baseline_psth, response_psth)

      %% IF neuron's response is significant, find receptive field metrics
      if is_sig
        if unsmoothed_recfield_metrics
            %% Grab and split unsmoothed PSTH for measures
            psth = psth_struct.(region).(event).(neuron).psth
            [pre_psth, post_psth] = split_psth
            baseline_psth = pre_psth(pre_start:pre_end)
            response_psth = post_psth(post_start:post_end)

        %% CLUSTER ANALYSIS
        if cluster_analysis
            %% Find clusters edges with a difference greater than or equal to bin gap
            cluster_edges = find(diff(suprathreshold_bins) >= bin_gap)
            cluster_struct = struct % Create struct to store clusters in
            max_cluster_rm = 0
            for cluster in cluster_edges
                %% Take current defined cluster and check if it has enough bins
                is_consecutive = consecutive_check(cluster_bins, min_consec_bins)
                if ~is_consecutive
                    continue %% Skip to next cluster since this cluster is too small
                cluster_struct.cluster_num.cluster = cluster
                %% The receptive field measures are also found for clusters and stored in the cluster struct
                cluster_rm = sum(cluster_response)
                if cluster_rm > max_cluster_rm
                    cluster_struct.primary_cluster = cluster
            cluster_struct.first_cluster = cluster_struct.cluster_1
            cluster_struct.last_cluster = cluster_struct.cluster_n
            %% Finished cluster analysis
            %% first cluster = first valid cluster, last cluster = last valid cluster
            %% primary cluster = cluster with max response magnitude between first and last bin latency for cluster
            %% END OF CLUSTER ANALYSIS
        
        %% Gather receptive field metrics for non clusters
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

%% GO through all significant neurons and normalize based on their responses across events
for neuron in sig_neurons
    %% Grab events for current neuron
    sig_events = sig_neurons.event(neuron)
    sig_magnitudes = sig_neuron.response_magnitude(neuron)
    max_magnitude = max(sig_magnitudes)
    norm_magnitude = sig_magnitudes ./ max_magnitude
    principal_event = sig_events(max_magnitude)
    total_sig_events = length(sig_events)
```  

# Input

* label_log: Struct with fields for each region in the dataset. Each field is a copy of the labels file with the selected channels only.

* psth_struct: Struct with the following fields:
  * all_events: total events x 1 cell array
    * Column 1: Event string
    * Column 2: total event trials X 1 double array of chronological event timestamps
  * region_name(s):  
    * relative_response: Matrix with dimension: trials x (neurons * total bins)
    * event_label: Nested struct with the following fields:
      * relative_response: event trials x (neurons * total bins)
      * psth: 1 x (neurons * total bins)
      * channel_name fields:
        * relative_response: event trials x (total bins)
        * psth: 1 x (total bins)

* bin_size: bin size used to create PSTH
* pre_time: Left edge of PSTH
* pre_start: Left edge of baseline window
* pre_end: Right edge of baseline window
* post_start: Left edge of response window
* post_end: Right edge of response window
* span: int that specifies # of bins to smooth in a sliding window average
  * Since smoothing is done with moving average filter, span must be odd and greater than or equal to 3 for smoothing to occur.
* threshold_scale: # of stds to scale background firing rate
* sig_check: int where 0 = no stats check, 1 = paired t test, 2 = ks test on baseline and response windows
* sig_alpha: Alpha value for statistical testing
* consec_bins: int # of consecutive bins required above threshold
* unsmoothed_recfield_metrics: to use smoothed or unsmoothed psth for measures
* analysis_column_names:  
```m
analysis_column_names = {'region', 'channel', 'event', 'significant', ...
  'background_rate', 'background_std', 'threshold', 'first_latency', 'last_latency', 'duration', ...
  'peak_latency', 'peak_response', 'corrected_peak', 'response_magnitude', 'corrected_response_magnitude', ...
  'total_sig_events', 'principal_event', 'norm_magnitude', 'recording_notes'};
```

# Output
## Receptive Field Results CSV File
When the receptive field analysis is ran from the batch_rec_field function, a CSV file named 'psth_receptive_field_results.csv' will be created and appended to with the information of all animals in the dataset ran by the batch analysis. 

|Variable Name| Description | 
|:-----------:|:----------:|
|filename|the filename of the recording|
|animal_id|animal id is extracted from the filename|
|exp_group|experimental group is extracted from the filename|
|exp_condition|experimental condition is extracted  from the filename|
|optional_info|optional information is extracted from the filename|
|date|date is extracted from the filename|
|record_session|recording session is extracted from the filename|
|baseline_start|the timepoint (relative to event start) that was designated as the start of the baseline window in the psth_config file|
|baseline_end|the timepoint (relative to event start) that was designated as the end of the baseline window in the psth_config file|
|window_end|the time window after event onset that was designated in the psth_config file|
|response_start|the timepoint (relative to event start) that was  designated as the start of the response window in the psth_config file|
|response_end|the timepoint (relative to event start) that was designated as the end of the response window in the psth_config file|
|bin_size|the bin size for the PSTH that was designated in the psth_config file|
|sig_alpha|the alpha value for statistical significance testing that was designated in the psth_config file|
|mixed_smoothing|designated in the config file, if value = 0, the psth is smoothed as defined by `span`. If value = 1, both the unsmoothed and smoothed PSTH are used to calculate response metrics (smoothed psth to calculate latency and duration; unsmoothed psth to calculate response magnitude, peak latency, and peak peak magnitude).
|sig_check|designated in the psth_config file, no statistical testing is performed if value = 0, paired t-test if value = 1, ks test on baseline and response windows if value = 2|
|consec_bins|designated in the psth_config file, the number of consecutive bins required above threshold for significance|
|span|designated in the psth_config file, the number of bins used to smooth the data using the moving average filter|
|threshold_scalar|designated in the psth_config file, the number of standard deviations used to determine `threshold`|
|cluster_analysis|designated in the psth_config file, cluster analysis is performed if value = 1, cluster analysis is not performed if value = 0|
|bin_gap|designated in the psth_config file, the number of bins that must be below threshold before designated as a new cluster|
|region|designated in the labels file, the cortical layer of the channel|
|sig_channels|designated in the labels file, the name of the signal channel in the recording file|
|user_channels|designated in the labels file, an arbitrary name of the signal channel created by the experimenter that can be manipulated to sort channels|
|event|event information is extracted from the recording file|
|significant|if the response is significant, the value = 1. If it is not significant, the value = 0.|
|background_rate|the mean firing rate of the psth across the baseline window|
|background_std|the standard deviation of the firing rate of the psth across the baseline window|
|avg_response|mean firing rate of the psth across the response window|
|response_window_rm|`response_magnitude` of all bins, regardless of significance|
|threshold|`background_rate` multiplied by the number of standard deviations designated by `threshold_scalar` in the psth_config file
|first_latency|if `significant` = 1, the timepoint of the first bin of the response window|
|last_latency|if `significant` = 1, the timepoint of the last bin of the response window|
|duration|`last_latency` subtracted from `first_latency|`
|peak_latency|the bin with the maximum firing rate|
|peak_response|the bin that has the maximum firing rate|
|corrected_peak|`background_rate` subtracted from `peak_response`|
|response_magnitude|the total firing rate of all bins in the response window|
|corrected_response_magnitude|`background_rate` subtracted from `response_magnitude`|
|total_sig_events|the total number of significant events|
|principal_event|the significant event that has the maximum magnitude|
|norm_response_magnitude|`response_magnitude` normalized to the `principal_event`| 
|recording_notes|notes on channels that are extracted from the labels file|
|tot_clusters||the total number of significant clusters|
|first_cluster_first_latency|`first_latency` of the first significant cluster of responses in the receptive field|
|first_cluster_last_latency|`last_latency` of the first significant cluster of responses in the receptive field|
|first_cluster_duration|`duration` of the first significant cluster of responses in the receptive field|
|first_cluster_peak_latency|`peak_latency` of the first significant cluster of responses in the receptive field|
|first_cluster_peak_response|`peak_response` of the first significant cluster of responses in the receptive field|
|first_cluster_corrected_peak|`corrected_peak` of the first significant cluster of responses in the receptive field|
|first_cluster_response_magnitude|`response_magnitude` of the first significant cluster of responses in the receptive field|
|first_cluster_corrected_response_magnitude|`corrected_response_magnitude` of the first significant cluster of responses in the receptive field|
|first_cluster_norm_response_magnitude|`norm_response_magnitude of the first significant cluster of responses in the receptive field|
|primary_cluster_first_latency|`first_latency` of the cluster that has the maximum response magnitude|
|primary_cluster_last_latency|`last_latency` of the cluster that has the maximum response magnitude|
|primary_cluster_duration|`duration` of the cluster that has the maximum response magnitude|
|primary_cluster_peak_latency|`peak_latency` of the cluster that has the maximum response magnitude|
|primary_cluster_peak_response|`peak_response` of the cluster that has the maximum response magnitude|
|primary_cluster_corrected_peak|`corrected_peak` of the cluster that has the maximum response magnitude|
|primary_cluster_response_magnitude|`response_magnitude` of the cluster that has the maximum response magnitude|
|primary_cluster_corrected_response_magnitude|`corrected_response_magnitude` of the cluster that has the maximum response magnitude|
|primary_cluster_norm_response_magnitude|`norm_response_magnitude` of the cluster that has the maximum response magnitude
|last_cluster_first_latency|`first_latency` of the last significant cluster of responses in the receptive field|
|last_cluster_last_latency|`last_latency` of the last significant cluster of responses in the receptive field|
|last_cluster_duration|the `duration` of the last significant cluster of responses in the receptive field|
|last_cluster_peak_latency|`peak_latency` of the last significant cluster of responses in the receptive field|
|last_cluster_peak_response|`peak_response` of the last significant cluster of responses in the receptive field|
|last_cluster_corrected_peak|`corrected_peak` of the last significant cluster of responses in the receptive field|
|last_cluster_response_magnitude|`response_magnitude` of the last significant cluster of responses in the receptive field|
|last_cluster_corrected_response_magnitude|`corrected_response_magnitude` of the last significant cluster of responses in the receptive field|
|last_cluster_norm_response_magnitude|`norm_response_magnitude` of the last significant cluster of responses in the receptive field|
---



## Matfile Output