# Purpose
Here we will go over how to run through a few example data sets for possible analyses that the codebase covers. We use the term pipeline to mean a series of function calls to manipulate and extract information from the data. This tutorial will cover the following pipelines:

* [parsing_main](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Parser-Main)
* [psth_main](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/PSTH:-PSTH-Main)
* [continuous_main](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Continuous-Main)

# Running the Parser
The first step in getting files formatted to run through a given pipeline analysis is to run the parser_main in Matlab. The parser currently supports following formats:

* plx/pl2 files with spike data and events
* rhd/rhs files with continuous data

Running the parser main requires a specific [file structure][file_layout] (see example provided with the codebase) and require two files to be ran:

* [parser_config.csv](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Parser-Config)
* [ex001_labels.csv](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Parser-Labels)

Required fie layout to run parser:
ABC stands for experiment identification code. There is a labels file for each directory that is going to be parsed. The data is organized by subject number and analyzed on a per subject (per directory) basis. The config file has a row for each subject with the parameters to use to parse those files.
## Before running parser_main
```
Project_ABC_experiment
    ├──ABC001_labels.csv
    ├──ABC###_labels.csv
    ├──parser_config.csv
    ├──raw
    |    ├──ABC001
    |    |    └──*.plx
    |    ├──ABC###
    |    |    └──*.plx
```
Once the parser_main is done running, it will save the results in a new directory `parsed_spike` or `parsed_continuous` on the same level as raw depending on the type of file you provide.
```
## After
Project_ABC_experiment
    ├──ABC001_labels.csv
    ├──ABC###_labels.csv
    ├──parser_config.csv
    ├──raw
    |    ├──ABC001
    |    |    └──*.plx
    |    ├──ABC###
    |    |    └──*.plx
    ├──parsed_spike
    |    ├──ABC001
    |    |    ├──*.mat
    |    |    └──ABC001_labels_log.csv
    |    ├──ABC###
    |    |    ├──*.mat
    |    |    └──ABC001_labels_log.csv
    |    └──parser_config_log.csv
```
## Running Parser Main
Before running the parser_main in Matlab, you should add the codebase to your Matlab path so that Matlab can find all the functions in the codebase. [See Matlab's documentation for more details on how to do this.](https://www.mathworks.com/help/matlab/ref/path.html) Assuming the codebase is on Matlab's path there are no other dependencies required to run the parser.

1. Run `parser_main` in Matlab's terminal
2. Select the project directory where your data is stored.

Try running this on the example data set included in the codebase to parse either the spike example or continuous example.






[file_layout]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/File-Layout