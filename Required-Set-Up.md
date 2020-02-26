# Big Picture
1. Organize data in specified directory format
2. Ensure data files match file name convention
3. Create label and config csv
4. Create parser to extract out event and neural timestamps if your raw files are not compatible with available parsers [See parser wiki for more details](https://github.com/Neurorobtics/Tilt-Project/wiki/Parser)
5. Make sure all dependencies are on Matlab's path
6. Run corresponding main function (If you wrote your own poarser, don't forget to change the parser call to your function name)

____
## Step 1: Organizing data

In order to run any of the code, the files must be organized in a certain way since the program makes certain assumption about file structure as it processes the data. The code is meant to run batch analysis on multiple animals so it expects a main directory with several sub-directories. Each sub-directory corresponds to a specific animal and inside the sub-directory should be all of the .plx or .pl2 files to be analyzed, as shown below.
___
### Example Layout:
```bash
Project Data
     ├──Animal_1
     │      ├──*.plx
     │      ├──StudyAnimalId_*_config.csv
     │      └──StudyAnimalId_labels.csv
     └──Animal_2
            ├──*.plx
            ├──StudyAnimalId_config.csv
            └──StudyAnimalId_labels.csv
```

After the files are finished being parsed, a new directory will appear. Depending on what functions are run in the main, it will alter add directories or append the information onto the files. This is what the overall structure will look like after running multiple functions.
## Elaborate Example Layout:
```bash
Project_ABC
     ├──Parsed
         ├──Animal_1
         ├──Animal_2
     ├──PSTH
         ├──Animal_1
             ├──receptive_field
         ├──Animal_2
             ├──receptive_field
             ├──classifier
         ├──ABC001_psth_config
     ├──MNTS
     ├──SEP
```



```bash
     ├──Animal_1
            ├──parsed (parser main)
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
___

## Step 2: Filename Convention
All files that are being ran through the code base have an assumed filename convention. Currently that convention looks a little like this:

EXA = Study ID; 001 = Animal ID; ExperimentalGroup = control, sham, etc; ExperimentalCondition = OpenLoop, Opt, etc.; # = recording session; YYYYMMDD = date; option = additional desired info; ext = file extension

`EXA001_ExperimentalGroup_ExperimentalCondition_#_YYYYMMDD_option.ext`

ex: `EXA001_control_opto_1_20190101_option.ext` and their type requirements are the following: `str_str_str_int_int_string.plx`

NOTE: Recording session type requirement will change from int to string in future versions.

____
## Step 3: Config and label CSVs

There are two expected .csv files required to run `main.m`: (1) a config file and (2) a label file.
### Config
The config file specifies the parameters used throughout your analysis and controls how the analysis is ran. A config file needs to present in every animal directory with the variables listed below and their value. See the [Config CSV wiki](https://github.com/Neurorobtics/Tilt-Project/wiki/Config-CSV#config) for more information.  
Since there are multiple forms of analysis that can be ran, the user must have the corresponding config. Possible config options are the following:

- [PSTH config](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/PSTH:-PSTH-config#config) (StudyAnimalId_psth_config.csv) 
- MNTS config (StudyAnimalId_mnts_config.csv)
- SEP config (coming soon) (StudyAnimalId_sep_config.csv)
- Kalman config (currently in development) (StudyAnimalId_kalman_config.csv)

### Labels
The labels file is used to select which neurons are used in the analysis. Similar to the config csv, a labels csv needs to be present in every animal directory. See the [Labels CSV page](https://github.com/Neurorobtics/Tilt-Project/wiki/Labels-CSV) for more details.

## Step 4: Parsing raw data
See the [Parser page](https://github.com/Neurorobtics/Tilt-Project/wiki/Parser) for more details.

## Step 5: Dependencies
Please see the [dependency page](https://github.com/Neurorobtics/Tilt-Project/wiki/Dependencies) for the list of required dependencies and what they are used for.

## Step 6: Main functions
See the corresponding main page for the desired analysis.
TODO: Create and link main pages
