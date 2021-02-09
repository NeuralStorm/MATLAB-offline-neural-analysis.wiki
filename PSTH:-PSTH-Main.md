# Purpose
This is effectively the master function that controls what happens with the raw data and what forms of analysis are ran for it. On the first batch analysis, you must run the [parser](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Parser-Main) ~~and the [label function](https://github.com/Neurorobtics/Tilt-Project/wiki/Labels-CSV)~~ to extract out the details from your raw files and to label the data accordingly. Below you will find the parameters that you can set in the config file.

# Parameters

## Input Parameters
None, instead you tweak the parameters inside of `psth_main.m`.

## Global Parameters
While the codebase does not use global variables in the traditional programming sense, there are parameters that will influence how the analysis is ran and the results of the analysis.

- label_channels - labels channels after files are finished being parsed. If the parser is ran then this must also be true, but this can be ran to relabel the channels as long as the parsed files exist.  
  - true: labels channels according to labels csv (must also be true if parse_files is true).  
  - false: does not label channels  
- bin_size - sets the bin size for the PSTH
- pre_time - time window before the event, pre and post times do not have to be equal
- pre_start - start of baseline window
- pre_end - end of baseline window
- post_time - time window after event, pre and post times do not have to be equal
- post_start - start of response window used for analysis
- post_end - end of response window used for analysis
- ignored_animals - boolean that controls if animal is looked at
- ignored_sessions - array of recording sessions to skip

## Parser Parameters
### Purpose
Parse data out of .plx files

- parse_files - Controls if the raw .plx files are parsed -> should only need to parse files once
  - true: parses .plx files (label_channels MUST also be true)
  - false: skips parsing
- total_trials - How many times an event was repeated going to be depricated (still used in neural_trajectories)
- total_events - Tells the code how many events to look for
- trial_lower_bound - Acts as a lower bound when finding events in the parser. Event channels with less than the lower bound will be skipped.
- is_non_strobed_and_strobed - Used to tell the parser if there is both strobed and non strobed animals in the animal set.  
  - true: Use the event map to map the non-strobed events to strobed events
  - false:
    - strobed only: will use strobed event values  
    - non-strobed only: will use event channel to label events
- event_map - Used to map non strobbed animal events to strobed event values -> assumes event channels are in categorical order

## Format PSTH Parameters
### Purpose
Creates PSTH by lining up channel timestamps and event timestamps
- create_psth - Controls if format_PSTH is ran
  - true: creates PSTH  
  - false: does not create the PSTH  
- wanted_events - If left empty, wanted_events will default to all events above lower threshold. To select specific events, you must know the specific channel the event happened in
- trial_range - Inclusive Range, if left empty it will use all available event. Otherwise, it will cut all trials outside of the range. ex: [1 300] would look at trials 1 through 300 and ignore any trials afterwards

## Receptive Field Analysis Parameters
### Purpose: Does a receptive field analysis on the PSTHs

- rf_analysis - Controls if receptive field analysis is ran
  - true: receptive field analysis will be ran on the PSTHs
  - false: receptive field analysis is skipped
- span - number of bins, centered on the current bin the moving average filter will be applied to
- threshold_scale - avg background activity + threshold_scale * standard deviation(background activity)
- sig_bins - determines how many consecutive bins are needed for significant response
- sig_check - Significant response first checks if there are enough consecutive bins and then applies one of the two tests below
  - 0 = no statistical testing;
  - 1 = two-sample t test on pre and post psth;
  - 2 = unpaired two-sample Kolmogorov-Smirnov test on pre and post psth

## Graph PSTH Parameters
### Purpose
Visual sanity check of PSTHs (saves figures as .fig and .png)

- make_psth_graphs - Controls if PSTH plots are made. 
  - true: plot the PSTH with event start and
     - Significant neurons: event start, threshold, first, and last bin latency
     - Nonsignificant neurons: event start and threshold
  - false: plot PSTH with event start
- make_region_subplot - Controls if a .fig image is made with all the PSTHs from a given region is created
  - true: will make individual plots and region subplots
    - [Requires scroll subplot dependency](https://www.mathworks.com/matlabcentral/fileexchange/7730-scrollsubplot)
  - false: Will only make individual plots
- sub_columns - determines how many columns are in the subplot

## Normalized Variance Parameters
### Purpose
Examine the variance of channels before event onset

- nv_analysis - Controls if normalized variance is calculated
  - true: calculates the normalized variance
  - false: does not do calculate the normalized variance
- epsilon - Used to prevent accidental division by 0
- norm_var_scaling - Used to scale the normalized variance depending on filter
- separate_events - Determines whether or not the event sets are combined or not for the normalized variance typically you will want to keep events separated
  - true: Keeps events in separate sets
  - false: Combines events into the same set

## PSTH Classification
### Purpose
Classifies each trial with a leave one out process to create event templates and taking the Euclidean distance for each bin between the event template and the trial template. The minimum distance found from taking the Euclidean distance from each event template is the classified event. This process can then be bootstrapped to find the random information and correct the information found from the confusion matrix generated from the classification process.
- psth_classify - Controls if psth classification is ran
  - psth_classify = true: classifies region population and unit data
  - psth_classify = false: does not classify the data
- bootstrap_classifier - Controls if psth classification is ran
  - True: bootstraps region population and unit data
  - False: does not bootstrap the data
- boot_iterations      - Sets how many bootstrap iterations are done (1 = classification only)
- calc_syn_red         - Contols if synergy redundancy calculation is made based on classification
- bootstrap_classifier - Controls if psth classification is ran
  - True: uses corrected information found from bootstrapping
  - False: Uses classifier information

## Information Analysis Parameters
### Purpose
Find the timing and count entropies for events as well as the mutual information.

- info_analysis - Controls if mutual information is calculated for dataset
  - True: Finds mutual info analysis
  - False: Skips mutual info analysis

# Output parameters
This function does not explicitly output anything, but the functions that you call will have various outputs and saved files. Please see the representative documentation for each function call.