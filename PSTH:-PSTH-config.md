# Purpose
The config file sets the parameters that are read in the psth_main function and controls the analysis pipeline. Each row is for a given directory while the columns contain the values. The first row contains all of the parameter names (aka the csv headers).

The config file needs to be present in the project directory along with the labels file. The configuration file is loaded and stored in a table using the import_config function.

Below you will find a table of the variables, the expected types, a brief description, and where the variables are used. More information can be found within each function's wiki. An example CSV is posted below the table.

# Filename convention
In order for the psth_main to find the proper config file, it will look at the project directory files for a psth_config.csv file. If there are more than one psth_config.csv files, it will display an error since it cannot choose which file is the correct file to use.

ex: psth_config.csv

# Config Example Layout
|dir_name|include_dir|include_sessions|psth_type|bin_size|window_start|window_end|baseline_start|baseline_end|response_start|response_end|create_psth|trial_lower_bound|trial_range|wanted_events|update_psth_windows|rf_analysis|span|threshold_scalar|consec_bins|sig_check|cell_sig_alpha|mixed_smoothing|cluster_analysis|bin_gap|cluster_flag|make_psth_graphs|user_chan_plot_order|make_unit_plot|make_region_subplot|sub_columns|sub_rows|nv_analysis|epsilon|norm_var_scaling|separate_events|info_analysis|psth_classify|bootstrap_classifier|boot_iterations|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|EXA001|1||psth|0.005|-0.2|0.2|-0.2|0|0|0.2|1|50|||1|TRUE|3|3|3|0|0.05|0|1|3|primary|TRUE|0|1|TRUE|3|2|TRUE|0.01|0.2|FALSE|TRUE|TRUE|TRUE|100|
|EXA002|0|2:5|pca|0.005|-0.2|0.2|-0.1|-0.05|0.05|0.2|1|50|||1|TRUE|3|3|1|0|0.05|0|0|3|n/a|TRUE|0|0|TRUE|3|2|TRUE|0.01|0.2|FALSE|TRUE|TRUE|TRUE|100|

# Config CSV description
---
## Global Parameters
|dir_name|include_dir|include_sessions|psth_type|bin_size|window_start|window_end|baseline_start|baseline_end
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|dir_name|String|Name of directory for parameters|Entire pipeline|
|include_dir|Boolean|Controls if dir is analyzed|Entire pipeline|
|include_sessions|Numeric array|Controls which recording sessions are analyzed. If empty, it takes all files|Entire pipeline|
|psth_type|String|PSTH: uses PSTH files, PCA: Uses PCA PSTH files, ICA: Uses ICA PSTH files|Entire pipeline|
|bin_size|Float or int|Bin size to make histogram|Entire pipeline|
|window_start|Float or int|Time window before event onset. Must be negative|Entire pipeline|
|window_end|Float or int|Time window after event onset Must be positive|Entire pipeline|
|baseline_start|Float or int|Start of baseline window used for analysis (must put negative sign if before event)|format psth, receptive field, normalized variance|
|baseline_end|Float or int|End of baseline window used for analysis (must put negative sign if before event)|format psth, receptive field, normalized variance|
|response_start|Float or int|Start of response window used for analysis|format psth, receptive field, psth classifier|
|response_end|Float or int|End of response window used for analysis|format psth, receptive field, psth classifier|
|<s>create_psth</s>|Boolean|Create PSTH format from parsed data|format psth|
|<s>update_psth_windows</s>|Boolean|Changes baseline and response windows|format psth|
|<s>rf_analysis</s>|Boolean|Run receptive field analysis on PSTH|receptive field, graph psth|
|<s>make_psth_graphs</s>|Boolean|Create PSTH graphs|graph psth|
|<s>nv_analysis</s>|Boolean|Run normalized variance analysis|normalized variance|
|<s>info_analysis</s>|Boolean|Run mutual info analysis|mutual info|
|<s>psth_classify</s>|Boolean|Run psth classification|PSTH classifier|
---
## PSTH
### format_psth
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|trial_lower_bound|Number| Lower estimate of roughly how many trials there should be. Used to verify event channels have proper number of events|format_psth|
|trial_range|Numerical array|Inclusive range for trials. When empty, takes all trials|format_psth|
|wanted_events|Array of ints|Controls which events are used. If empty, uses all events.|format_psth|
|update_psth_windows|Boolean|Controls if response and baseline windows are update|format_psth|
---

### Receptive Field Analysis
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|smoothing (currently `span`)|Int|Odd, nonzero int. span < 3 = no smoothing, span > 3 = smoothing with moving average filter. If even, span = # - 1 (see `span` parameter of matlab `smooth` function)|rf_analysis|
|threshold_scalar|Float or int|Scales background firing rate standard deviation for threshold|rf_analysis|
|consec_bins|Int|# consecutive bins needed above threshold for significance|rf_analysis|
|sig_check|Int|Control statistical check for significant response. 0 = no test, 1 = paired t test, 2 = paired ks test|rf_analysis|
|cell_sig_alpha|Float|Sets alpha for statistical test used in sig check|rf_analysis|
|mixed_smoothing|Int|smoothed: FBL, LBL, unsmoothed: response magnitude, peak magnitude. 0 = unsmoothed, 1 = smoothed |rf_analysis|
|cluster_analysis|Boolean|Controls if clusters are found and their corresponding metrics|rf_analysis, graph_psth|
|bin_gap|Int|Controls how many bins must be below threshold before designated as new cluster|rf_analysis|
---


## Remaining Analysis Options
Once you have chosen the PSTH format or the MNTS format followed by PCA or ICA, these are the remaining analysis that can be ran on the subsequent PSTHs generated from above.


### PSTH Graphing
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|user_chan_plot_order|Boolean|Allows user to control channel plot order in region subplot by using numerical order defined in the labels file in the user channel column|psth graph|
|make_region_subplot|Boolean|Plot all units on single .fig|psth graph|
|make_unit_plot|Boolean|Controls if individual unit files are saved in graph directory|psth graph|
|sub_columns|Int|# columns shown in subplot figure per scroll|psth graph|
|sub_rows|Int|# rows shown in subplot figure per scroll|psth graph|
|rf_analysis|Boolean|If true, graphs will include threshold, first, and last bin latency|receptive field, psth graph|
|cluster_analysis|Boolean|If true, plot cluster instead of overall response|receptive field, psth graph|
|cluster_flag|String|first: Plot first cluster, Primary: Plot primary cluster based on response magnitude, Last: Plot last cluster|
---


### Normalized Variance Analysis
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|epsilon|Float|Constant used to prevent division by zero|nv_calc|
|norm_var_scaling|Float|Scale the normalized variance|nv_calc|
|separate_events|Boolean|Separate event trials or combine all trials|nv_calc|
---


### PSTH Classifier
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|bootstrap_classifier|Boolean|Find random info via bootstrapping|PSTH classifier|
|boot_iterations|Int|How many iterations used to find avg random info|PSTH classifier|
