# Purpose
The config file sets the parameters that are read in the `mnts_main` function and controls the analysis pipeline. Each row is for a given directory while the columns contain the values. The first row contains all of the parameter names (aka the csv headers).

The config file needs to be present in the project directory along with the labels file. The configuration file is loaded and stored in a table using the import_config function.

Below you will find a table of the variables, the expected types, a brief description, and where the variables are used. More information can be found within each function's wiki. An example CSV is posted below the table.

# Filename convention
In order for the `mnts_main` to find the proper config file, it will look at the project directory files for a `mnts_config.csv` file. If there are more than one `mnts_config.csv` files, it will through an error since it cannot choose which file is the correct file to use.

ex: `mnts_config.csv`

# Config Example Layout
|dir_name|include_dir|include_sessions|bin_size|window_start|window_end|baseline_start|baseline_end|response_start|response_end|create_mnts|trial_lower_bound|trial_range|wanted_events|pc_analysis|feature_filter|feature_value|ic_analysis|ic_pc|extended|sphering|anneal|anneal_deg|stop|max_steps|bias|momentum|rnd_reset|verbose|convert_mnts_psth|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|EXA001|1||0.005|-0.2|0.2|-0.2|0|0|0.2|1|50|||1|all||1|0|0|on|0.9|70|0.0000001|512|on|0|FALSE|off|1|


# Config CSV description
---
## Global Parameters
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|dir_name|String|Name of directory for parameters|Entire pipeline|
|include_dir|Boolean|Controls if dir is analyzed|Entire pipeline|
|include_sessions|Numeric array|Controls which recording sessions are analyzed. If empty, it takes all files|Entire pipeline|
|bin_size|Float or int|Bin size to make histogram|Entire pipeline|
|window_start|Float or int|Time window before event onset. Must be negative|Entire pipeline|
|window_end|Float or int|Time window after event onset Must be positive|Entire pipeline|
|baseline_start|Float or int|Start of baseline window used for analysis (must put negative sign if before event)|format psth, receptive field, normalized variance|
|baseline_end|Float or int|End of baseline window used for analysis (must put negative sign if before event)|format psth, receptive field, normalized variance|
|response_start|Float or int|Start of response window used for analysis|format psth, receptive field, psth classifier|
|response_end|Float or int|End of response window used for analysis|format psth, receptive field, psth classifier|
|create_mnts|Boolean|Create MNTS format from parsed data|format mnts|
|pc_analysis|Boolean|Run PCA on MNTS|calc pc|
|pc_analysis|Boolean|Run ICA on MNTS|calc ic|
|convert_mnts_psth|Boolean|Convert MNTS after pca/ica to PSTH format|Allows for PSTH analysis|
---
## MNTS functions
### create_mnts parameters
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|trial_lower_bound|Number| Lower estimate of roughly how many trials there should be. Used to verify event channels have proper number of events|format_psth|
|trial_range|Numerical array|Inclusive range for trials. When empty, takes all trials|format_psth|
|wanted_events|Array of ints|Controls which events are used. If empty, uses all events.|format_psth|
---
### pc_analysis parameters
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|feature_filter|String|'all': takes all pcs; 'percent_var': Takes min components that explains set % variance; 'pcs': Takes set num of pcs'|calc pc|
|feature_value|Int|'all': NaN, 'percent_var': desired % (ex: 50), 'pcs': desired # of pcs (ex: 3)|calc pc|
---
### ic_analysis parameters
Note: Documentation taken from Matlab when running "help runica". See EEGlab's documentation for more details.
|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|ic_pc|int|# of pcs to use in ICA. 0 = no PCA|calc_ica|
|extended|int|perform tanh() "extended-ICA" with sign estimation N training blocks. If N > 0, automatically estimate the number of sub-Gaussian sources. If N < 0, fix number of sub-Gaussian comps to -N [faster than N>0] (default|0 -> off)| calc ic|
|sphering|string|['on'/'off'] flag sphering of data (default -> 'on')|calc ic|
|anneal|float|annealing constant (0,1] (defaults -> 0.90, or 0.98, extended) controls speed of convergence|calc ic|
|anneal_deg|int|degrees weight change for annealing (default -> 70)|calc ic|
|stop|float|stop training when weight-change < this (default -> 1e-6 if less than 33 channel and 1E-7 otherwise)|calc ic|
|max_steps|int|max number of ICA training steps    (default -> 512)|calc ics|
|bias|string|['on'/'off'] perform bias adjustment    (default -> 'on')|calc ic|
|momentum|float|[0<f<1] training momentum (default -> 0)|calc ic|
|rnd_reset|string|['on'|'off'] reset the random seed. Default is off (although it used to be on prior to 2015. This means that ICA will always return. the same decomposition unless this option is set to 'on'.|calc ic|
|verbose|string|give ascii messages ('on'/'off') (default -> 'on')|calc ic|