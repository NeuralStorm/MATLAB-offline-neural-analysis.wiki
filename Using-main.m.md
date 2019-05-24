# Filename Convention
The raw *.plx files passed into the analysis pipeline have a required naming convention that must be followed. Currently that convention looks a little like this:

EXA = Study ID; 001 = Animal ID; ExperimentalGroup =control, sham, etc; # = recording session; YYYYMMDD = date

`EXA.001.ExperimentalGroup.#.YYYYMMDD.plx`

ex: `EX.01.control.1.20190101.plx` and their type requirements are the following: `str.int.str.int.int.plx`

However, this naming format will soon be changed to the following format:

`EXA001_ExperimentalGroup_#_YYYYMMDD.plx`

ex: `EX01_control_1_20190101.plx` and their type requirements are the following: `str.str.int.int.plx`

# Initial Directory Structure
In order to run any of the code, the files must be organized in a certain way since the program makes certain assumption about file structure as it processes the data. The code is meant to run batch analysis on multiple animals so it expects a main directory with several sub-directories. Each sub-directory corresponds to a specific animal and inside the sub-directory should be all of the .plx or .pl2 files to be analyzed, as shown below.
___
## Example Layout:
```bash
Animal
     ├──Animal_1
     │      ├──*.plx
     │      └──Animal.1.labels.csv
     └──Animal_2
            ├──*.plx
            └──Animal.2.labels.csv
```
Side note: The naming convention for the labels file will also change to `animalId_labels.csv`. (Ex: `animal1_labels.csv`).
___
There are two expected .csv files required to run `main.m`: (1) a config file and (2) a label file.
# Config
The config file specifies the parameters that control the analysis that main runs on your dataset. A config file needs to present in every animal directory with the variables listed below and their value. Below you will find a table of the variables, the expected types, the description, and where the variables are used.

|Variable Name|Type| Description |Variable use|
|:-----------:|:--:| :----------:|:----------:|
|label_channels|Boolean|Controls if neurons are labeled according to labels csv|Determines later structure fields.|
|bin_size|Float or int|Size of bin to bin neural activity|format_PSTH, graph_PSTH, influences receptive field analysis|
|pre_time|Float or int| Pre time window before event onset|format_PSTH, graph_PSTH, influences receptive field analysis and normalized variance analysis|
|post_time|Float or int|Post time window after event onset|format_PSTH, graph_PSTH, influences receptive field analysis|
|ignore_animal|Boolean|Controls if animal will be ignored in analysis|Top level, controls if animal is even looked at.|
|parse_files|Boolean|Controls if .plx files are parsed|parser|
|total_trials|Int|Total trials for each event|parser|
|trial_lower_bound|Int|Lower limit of expected trials for each event|parser|
|total_events|Int|How many events are there|parser|
|is_non_strobed_and_strobed|Boolean|Controls mapping between strobed and non strobed recordings|parser|
|event_map|Array of ints|Control how event channels are mapped when above is true. Can be left empty if above is false.|parser|
|create_psth|Boolean|Controls if PSTH is created from data|format_psth|
|trial_range|Array with 2 ints|Inclusive range that will slice the trial timestamps within range. If left empty, it will look at all events.|format_psth and everything downstream|
|wanted_events|Array of ints|Controls which events are analyzed. If empty, it looks at all events.|format_psth and everything downstream|
|rf_analysis|Boolean|Controls if receptive field analysis is ran.|receptive_field_analysis|
|span|Int|Controls how many bins are smoothed for receptive field analysis.|receptive_field_analysis|
|threshold_scale|Float or int|Determines how many standard deviation of the background firing rate the threshold is scaled by|receptive_field_analysis|
|sig_bins|Int|Determines how many consecutive bins are needed above threshold for a response to be significant.|receptive_field_analysis|
|sig_check|Int|Determines how a significant response is determined. 0: Only uses the threshold and consecutive bins. 1: Uses two-sample t test on pre and post psth 2: unpaired two-sample Kolmogorov-Smirnov test on pre and post psth|receptive_field_analysis|
|make_psth_graphs|Boolean|Creates PSTH graphs from the PSTH.|graph_PSTH|
|make_region_subplot|Boolean|Creates a single .fig with all of the neurons PSTH for a given region.|graph_PSTH|
|sub_columns|Int|Determines how many PSTHs are plotted on a given row.|graph_PSTH|
|nv_analysis|Boolean|Controls if the normalized variance analysis is ran on the dataset.|nv_calc|
|epsilon|Float|Constant used to prevent division by zero. See Chruchland et al. 2006 for more details.|nv_calc|
|norm_var_scaling|Float|Used to scale the normalized variance depending on filter. See Chruchland et al. 2006 for more details.|nv_calc
|separate_events|Boolean|Controls if event trials are separated or combined for the normalized variance analysis.|nv_calc|
|info_analysis|Boolean|Controls if mutual information analysis and the PSTH classifier is ran.|mutual_info, PSTH classifier|
|unit_classification|Boolean|Controls if the PSTH classifier tries to classify trials with the region population or individual neurons.|PSTH classifier|
|boot_iterations|Int|Controls how many bootstrap iterations are ran to remove the random information from the information extraction from the PSTH based classifier.|PSTH classifier|


# Labels
As you might have noticed, a labels file is also needed in each sub-directory, which is needed to label the channels for all future processing after the initial parsing. 
## Example labels.csv:

| Channels      | Label         | Value |RecordingSession|Date     |Notes|
| :-----------: |:-------------:| :----:|:--------------:|:-------:|:---:|
| sig001a       | Right         | 1     |1               |YYYYMMDD |Blah |
|     ...       |      ...      |  ...  |...             |...      |...  |
| sig064d       | Left          |     2 |1               |YYYYMMDD |Blah |
| sig001a       | Right         | 1     |2               |YYYYMMDD |Blah |
|     ...       |      ...      |  ...  |...             |...      |...  |
| sig064d       | Left          |     2 |2               |YYYYMMDD |Blah |
___
# More on Directory Structure
After the files are finished being parsed, a new directory will appear. Depending on what functions are run in the main, it will alter add directories or append the information onto the files. This is what the overall structure will look like after running multiple functions.
## Elaborate Example Layout:
```bash
Animal
     ├──Animal_1
            ├──parsed_plx (parser.m)
            │  ├──failed (only generated when error occurs in processing)
            │  │  └──*.mat
            │  ├──psth (format_psth.m)
            │  │  ├──receptive_field_analysis (receptive_field_analysis.m)
            │  │  │  └──*.mat
            │  │  ├──psth_graphs (graph_psth.m)
            │  │  │  └──*.mat
            │  │  ├──normalized_variance_analysis (nv_calculation.m)
            │  │  │  └──*.mat
            │  │  ├──classifier (crude_bootstrapper.m)
            │  │  │ └──*.mat
            │  │  └──*.mat
            │  └──*.mat
            ├──*.plx
            └──Animal_1_labels.csv
```
This is not an exhaustive file structure of all the directories created, but simply to give you an idea of how the files are stored. The failed directories are only generated when an error occurs at a given step and if you go into the failed directory and look at the generated .mat file it will tell you more on what went wrong.