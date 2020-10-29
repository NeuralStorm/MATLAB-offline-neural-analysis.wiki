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

## Running Parser Main
Before running the parser_main in Matlab, you should add the codebase to your Matlab path so that Matlab can find all the functions in the codebase. [See Matlab's documentation for more details on how to do this.](https://www.mathworks.com/help/matlab/ref/path.html) Assuming the codebase is on Matlab's path there are no other dependencies required to run the parser.

1. Run `parser_main` in Matlab's terminal
2. Select the project directory where your data is stored.

Try running this on the example data set included in the codebase to parse either the spike example or continuous example.






[file_layout]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/File-Layout