# Filename Convention
The raw *.plx/*.pl2 files passed into the analysis pipeline have a required naming convention that must be followed. Currently that convention looks a little like this:
## New File Format
EXA = Study ID; 001 = Animal ID; ExperimentalGroup =control, sham, etc; # = recording session; YYYYMMDD = date

`EXA001_ExperimentalGroup_#_YYYYMMDD_option.plx`

ex: `EX01_control_1_20190101.plx` and their type requirements are the following: `str_str_int_int_string.plx`


## Old File Format
`EXA.001.ExperimentalGroup.#.YYYYMMDD.plx`

ex: `EX.01.control.1.20190101.plx` and their type requirements are the following: `str.int.str.int.int.plx`

# Initial Directory Structure
In order to run any of the code, the files must be organized in a certain way since the program makes certain assumption about file structure as it processes the data. The code is meant to run batch analysis on multiple animals so it expects a main directory with several sub-directories. Each sub-directory corresponds to a specific animal and inside the sub-directory should be all of the .plx or .pl2 files to be analyzed, as shown below.
___
## Example Layout:
```bash
Project Data
     ├──Animal_1
     │      ├──*.plx
     │      ├──StudyAnimalId_config.csv
     │      └──StudyAnimalId_labels.csv
     └──Animal_2
            ├──*.plx
            ├──StudyAnimalId_config.csv
            └──StudyAnimalId_labels.csv
```
___
There are two expected .csv files required to run `main.m`: (1) a config file and (2) a label file.
# Config
The config file specifies the parameters used throughout your analysis and controls how the analysis is ran. A config file needs to present in every animal directory with the variables listed below and their value. See the [Config CSV wiki](https://github.com/Neurorobtics/Tilt-Project/wiki/Config-CSV#config) for more information.

# Labels
As you might have noticed, a labels file is also needed in each sub-directory, which is needed to label the channels for all future processing after the initial parsing. 
## Example labels.csv:

| sig_channels  |user_channels| label         | label_id|recording_session|date     |recording_notes|
| :-----------: |:-----:|:-------------:| :------:|:---------------:|:-------:|:-------------:|
| sig001a       |sig001 | Right         | 1       |1                |YYYYMMDD |Blah           |
|     &#8942;   |&#8942;|    &#8942;    |  &#8942;|&#8942;          |&#8942;  |&#8942;        |
| sig064d       |sig064 | Left          |     2   |1                |YYYYMMDD |Blah           |
| sig001a       |sig001 | Right         | 1       |2                |YYYYMMDD |Blah           |
|    &#8942;    |&#8942;|    &#8942;    |  &#8942;|&#8942;          |&#8942;  |&#8942;        |
| sig064d       |sigg064| Left          |     2   |2                |YYYYMMDD |Blah           |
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