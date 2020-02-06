# Config
The config file is a two column csv. Column one contains the variable name and column two contains its value. A config file needs to be present in every animal directory.The config csv needs to match the variable names listed in the table. 

[note: this configuration file is loaded and stored in a struct using the import_config function and is outside the general users control].

Below you will find a table of the variables, the expected types, a brief description, where the variables are used, and when a variable is required. More information can be found within each function's wiki. An example CSV is posted below the table.
## Config CSV description
---
### Required
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|parse_files|Boolean|Controls if .plx/.pl2 files are parsed|parser|Yes|
|label_channels|Boolean|Label neurons according to labels csv|Determines later structure fields.|Yes|
|create_psth|Boolean|Format PSTH from parsed data|format_psth|Yes|
|rf_analysis|Boolean|Run receptive field analysis|receptive_field_analysis|Yes|
|make_psth_graphs|Boolean|Create PSTH graphs|graph_PSTH|Yes|
|nv_analysis|Boolean|Run normalized variance analysis|nv_calc|Yes|
|info_analysis|Boolean|Run mutual info analysis|mutual_info|Yes|
|psth_classify|Boolean|Run psth classification|PSTH classifier|Yes|
|create_mnts|Boolean|Creates data structure for PCA/ICA|PCA, ICA|Yes|
|pc_analysis|Boolean|Run PCA and create PSTHs from components|calc_pca, downstream analysis|Yes|
|ic_analysis|Boolean|Run ICA and create PSTHs from components|calc_ica, downstream analysis|Yes|
|bin_size|Float or int|Bin size to make histogram|Most functions|Yes|
|pre_time|Float or int| Pre time window before event onset|Most functions|Yes|
|post_time|Float or int|Post time window after event onset|Most functions|Yes|
|ignore_animal|Boolean|Skip animal|Top level, controls if animal is even looked at.|Yes|
---
### Parser
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|total_trials|Int|Total trials for each event|parser|When parse_files true|
|trial_lower_bound|Int|Lower limit of expected trials for each event|parser, format Psth|When parse_files or format_psth true|
|total_events|Int|How many events are there|parser|When parse_files true|
|is_non_strobed_and_strobed|Boolean|Recordings is a mix of strobed and non strobed|parser|When parse_files true|
|event_map|Array of ints|Maps strobed to non strobed. Can be left empty|parser|When parse_files true|
---
## PSTH or MNTS?
### format_psth
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|trial_range|Array with 2 ints|Inclusive range for trials. When empty, takes all trials|format_psth|When create_psth true|
|wanted_events|Array of ints|Controls which events are used. If empty, uses all events.|format_psth|When create_psth true|
---
### format_mnts
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|trial_range|Array with 2 ints|Inclusive range for trials. When empty, takes all trials|format_psth|When create_mnts true|
|wanted_events|Array of ints|Controls which events are used. If empty, uses all events.|format_psth|When create_mnts true|
---
## PCA or ICA?
### PCA
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|feature_filter|String|'all': uses all pcs, 'percent_var': pc selection based on % variance explained, 'pcs': first x components| calc_pca|When pc_analysis true|
|feature_value|int|'all': 0, 'percent_var': 1-100%, 'pcs': # of pcs|calc_pca|When pc_analysis true|
---
### ICA
ICA is done by EEGLab. Therefore, you must have EEGLab in order to run this analysis. See their documentation for runica() for more details on the parameters that can be set. Not all parameters are allowed to be changed for simplicity.  

|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|ic_pc|int|#pcs used for ICA, default = 0|calc_ica|When ic_analysis true|
|extended|Int|# blocks for extended-ica|calc_ica|When ic_analysis true|
|sphering|String|'on': spheres data, 'off': doesnt sphere data, default = 'on'|calc_ica|When ic_analysis true|
|anneal|Float or string|controls speed of convergence. Can set anneal to default for defaults. (0, 1] default: .9, if extended: .98|calc_ica|When ic_analysis true|
|anneal_deg|Int|Weight change for anneal, default = 70|calc_ica|When ic_analysis true|
|stop|Float or string|Stops training when weight change is less than stop. Can set stop to default for default action. default = 1e-6, tot channels < 33, default = 1e-7|calc_ica|When ic_analysis true|
|max_steps|Int|Max training steps, default = 512|calc_ica|When ic_analysis true|
|bias|String|bias adjustment, default = 'on'|calc_ica|When ic_analysis true|
|momentum|float|Training momentum [0<#<1], default = 0|calc_ica|When ic_analysis true|
|rnd_reset|boolean|Control if random seed is reset to return same decmposition. Default = false|calc_ica|When ic_analysis true|
|verbose|String|Give detailed messages in terminal. default = 'off'|calc_ica|When ic_analysis true|


### Receptive Field Analysis
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|span|Int|How many bins smoothed when finding significant response|rf_analysis|When rf_analysis true|
|threshold_scale|Float or int|Scales background firing rate standard deviation for threshold|rf_analysis|When rf_analysis true|
|sig_bins|Int|# consecutive bins needed above threshold for significance|rf_analysis|When rf_analysis true|
|sig_check|Int|Control statistical check for significant response|rf_analysis|When rf_analysis true|
---


## Remaining Analysis Options
Once you have chosen the PSTH format or the MNTS format followed by PCA or ICA, these are the remaining analysis that can be ran on the subsequent PSTHs generated from above.


### PSTH Graphing
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|make_region_subplot|Boolean|Plot all units on single .fig|graph_PSTH|When make_psth_graphs true|
|sub_columns|Int|# columns shown in subplot figure per scroll|graph_PSTH|When make_psth_graphs true|
|sub_rows|Int|# rows shown in subplot figure per scroll|graph_PSTH|When make_psth_graphs true|
---


### Normalized Variance Analysis
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|epsilon|Float|Constant used to prevent division by zero|nv_calc|When nv_analysis true|
|norm_var_scaling|Float|Scale the normalized variance|nv_calc|When nv_analysis true|
|separate_events|Boolean|Separate event trials or combine all trials|nv_calc|When nv_analysis true|
---


### PSTH Classifier
|Variable Name|Type| Description |Variable use|Required|
|:-----------:|:--:| :----------:|:----------:|:------:|
|bootstrap_classifier|Boolean|Find random info via bootstrapping|PSTH classifier|When psth_classify true|
|boot_iterations|Int|How many iterations used to find avg random info|PSTH classifier|When psth_classify true|



## Example Config CSV
|key|value|
|:------:|:---:|
|parse_files|true|
|label_channels|true|
|create_psth|true|
|rf_analysis|true|
|make_psth_graphs|true|
|nv_analysis|true|
|info_analysis|true|
|psth_classify|true|
|create_mnts|true|
|pc_analysis|true|
|ic_analysis|true|
|bin_size|0.005|
|pre_time|0.1|
|post_time|0.2|
|ignore_animal|false|
|total_trials|100|
|trial_lower_bound|50|
|total_events|4|
|is_non_strobed_and_strobed|true|
|event_map|1,3,4,6|
|trial_range|1 300|
|wanted_events|1,3,4|
|span|3|
|threshold_scale|1.65|
|sig_bins|3|
|sig_check|1|
|make_region_subplot|true|
|sub_columns|4|
|sub_rows|2|
|epsilon|0.01|
|norm_var_scaling|0.2|
|separate_events|false|
|bootstrap_classifier|true|
|boot_iterations|100|
|feature_filter|percent_var|
|feature_value|70|
|ic_pc|0|
|extended|0|
|sphering|on|
|anneal|default|
|anneal_deg|70|
|stop|default|
|max_steps|512|
|bias|on|
|momentum|0|
|rnd_reset|0|
|verbose|off|

