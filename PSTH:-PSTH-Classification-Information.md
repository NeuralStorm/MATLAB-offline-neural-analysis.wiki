# Purpose
PSTH_Main will classify each trial with a leave one out process to create event templates. Then, it will take the Euclidean distance for each bin between the event template and the trial template. The minimum distance found from taking the Euclidean distance from each event template is the classified event. This process can then be bootstrapped to find the random information and correct the information found from the confusion matrix generated from the classification process.

# Output
## PSTH Classification Information CSV Files
This process generates a file named 'psth_unit_classification_info.csv' and 'psth_pop_classification_info.csv'. The variables used in these csv files and their descriptions are listed in the following table.

|Variable Name| Description | 
|:-----------:|:----------:|
|record_session|recording session is extracted from the filename|
|bin size|the bin size for the PSTH that was designated in the psth_config file|
|window_start|the time window before event onset that was designated in the psth_config file|
|baseline_start|the timepoint (relative to event start) that was designated as the start of the baseline window in the psth_config file|
|baseline_end|the timepoint (relative to event start) that was designated as the end of the baseline window in the psth_config file|
|window_end|the time window after event onset that was designated in the psth_config file|
|response_start|the timepoint (relative to event start) that was designated as the start of the response window in the psth_config file|
|response_end|the timepoint (relative to event start) that was designated as the end of the response window in the psth_config file|
|bootstrap_classifier|True = uses corrected information found from bootstrapping, False = uses classifier information|
|boot iterations|the number of bootstrap iterations that are done. If value = 1, then classification only|
|selected_events|...|
|region|designated in the labels file, the cortical layer of the channel|
|sig_channels|designated in the labels file, the name of the signal channel in the recording file|
|user_channels|designated in the labels file, an arbitrary name of the signal channel created by the experimenter that can be manipulated to sort channels|
|performance|average of the ...|
|mutual_info|... |
|boot_info|...|
|corrected_info|...|
|synergy_redundancy|...|
|synergistic|If value = 1, then `synergy_redundancy` > 0. If value = 0, then `synergy_redundancy` is not > 0|







