# Purpose
The purpose of the PSTH Receptive Field Analysis is (1) To determine if a response is significant, and (2) If the response is significant, identify the first, last, and peak latencies, the response magnitude, peak magnitude, and other measures of interest about the response.

![Receptive Field Visualization](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/blob/master/images/psth_visualization.png)

# Significance Determination
There are several ways to determine if a channel has a significant response to a given event type. Here, we will outline the parameters that can be used to determine if the channel had a significant response.

* How should significance be determined with `mixed_smoothing`?
  * `mixed_smoothing` finds fbl, lbl, and duration on smoothed psth
  * `mixed_smoothing` finds rm and peak on unsmoothed psth
  * since smoothed is used to determine window to look it seems like `mixed_smoothing` should use smooth psth to determine significance?

1. Channel psth is smoothed with a moving average filter
  * user can set `span` to control smoothing
  * if span < 3, no smoothing happens
  * if span is even, matlab will do span - 1 to make it odd
2. Determine threshold
  * threshold = background firing rate + (threshold_scalar * std(background firing rate))
  * user can set `threshold_scalar` to any scalar value
3. Check to see if enough consecutive bins are above threshold
  * user can set `consec_bins` to an int value of number of consecutive bins they want
4. Statistical testing (if selected)
  * check to see if baseline psth is statistically different from response psth
  * user can set `sig_check`
    * 0 = none, 1 = two sample t test, 2 = two sample ks test

# Calculations
## Questions
* response_window_rm: is this affected by `mixed_smoothing`
  * will be done on the unsmoothed psth if mixed_smoothing
  * change to `response_window_tot_spikes`
* avg_response: is this affected by `mixed_smoothing`?  
  * will be done on the unsmoothed psth if mixed_smoothing
  * `response_window_FR`  


|Variable Name| Description | 
|:-----------:|:----------:|
|background_rate|the mean firing rate of the psth across the baseline window|
|background_std|the standard deviation of the firing rate of the psth across the baseline window|
|avg_response|mean firing rate of the psth across the response window|
|response_window_rm|`response_magnitude` of all bins, regardless of significance|
|threshold|`background_rate` multiplied by the number of standard deviations designated by `threshold_scalar` in the config file|
|first_latency|timepoint of the first bin of the response window above threshold|
|last_latency|timepoint of the last bin of the response window above threshold|
|duration|`last_latency` subtracted from `first_latency`|
|peak_latency|the bin with the maximum firing rate|
|peak_response|the bin that has the maximum firing rate|
|corrected_peak|`background_rate` subtracted from `peak_response`|
|response_magnitude|sum of all bins between first and last bin above threshold (inclusive)|
|corrected_response_magnitude|`background_rate` subtracted from `response_magnitude`|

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
|baseline_start|the timepoint (relative to event start) that was designated as the start of the baseline window in the config file|
|baseline_end|the timepoint (relative to event start) that was designated as the end of the baseline window in the config file|
|window_end|the time window after event onset that was designated in the config file|
|response_start|the timepoint (relative to event start) that was  designated as the start of the response window in the config file|
|response_end|the timepoint (relative to event start) that was designated as the end of the response window in the config file|
|bin_size|the bin size for the PSTH that was designated in the config file|
|sig_alpha|the alpha value for statistical significance testing that was designated in the config file|
|mixed_smoothing|designated in the config file, if value = 0, the psth is smoothed as defined by `span`. If value = 1, both the unsmoothed and smoothed PSTH are used to calculate response metrics (smoothed psth to calculate latency and duration; unsmoothed psth to calculate response magnitude, peak latency, and peak peak magnitude).
|sig_check|designated in the config file, no statistical testing is performed if value = 0, paired t-test if value = 1, ks test on baseline and response windows if value = 2|
|consec_bins|designated in the config file, the number of consecutive bins required above threshold for significance|
|span|designated in the config file, the number of bins used to smooth the data using the moving average filter|
|threshold_scalar|designated in the config file, the number of standard deviations used to determine `threshold`|
|cluster_analysis|designated in the config file, cluster analysis is performed if value = 1, cluster analysis is not performed if value = 0|
|bin_gap|designated in the config file, the number of bins that must be below threshold before designated as a new cluster|
|region|designated in the labels file, the cortical layer of the channel|
|sig_channels|designated in the labels file, the name of the signal channel in the recording file|
|user_channels|designated in the labels file, an arbitrary name of the signal channel created by the experimenter that can be manipulated to sort channels|
|event|event information is extracted from the recording file|
|significant|if the response is significant, the value = 1. If it is not significant, the value = 0.|
|background_rate|the mean firing rate of the psth across the baseline window|
|background_std|the standard deviation of the firing rate of the psth across the baseline window|
|avg_response|mean firing rate of the psth across the response window|
|response_window_rm|`response_magnitude` of all bins, regardless of significance|
|threshold|`background_rate` multiplied by the number of standard deviations designated by `threshold_scalar` in the config file
|first_latency|if `significant` = 1, the timepoint of the first bin of the response window above threshold|
|last_latency|if `significant` = 1, the timepoint of the last bin of the response window above threshold|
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
|tot_clusters|the total number of clusters in the response window|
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