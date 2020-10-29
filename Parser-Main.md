# Purpose
The purpose of the codebase parser is to read in neural data recorded from various recording systems, and save that data in MATLAB format (.mat file) structured in a way that can be utilized in the rest of the codebase. This initial parsing step is required for all recordings to use the rest of the codebase. Currently, the parser supports the following file types: 
  * Spike Time Data from **Plexon .plx and .pl2 files** (continuous data in this format to be added in a future version)
  * Continuous Data from **Intan .rhd and .rhs files**
---
# Required Setup
1. Raw data files must be located in the proper file tree and have properly formatted filenames. Refer to the [required set up page][required_setup]
for details.
2. [Labels files][labels] for each subject located in the experiment folder, including all channels or neurons wanted in the analysis. 
   * Example: ABC###_labels.csv  (ABC = project id, ### = animal id)
3. A [parser config file][parser_config]  located in the experiment folder. 
   * Example: parser_config.csv 

# Usage
In terminal run:
```m
parser_main
```
This will bring up a user interfrace prompting you to select the project directory with your `raw` directory and your config and label files.

---
# Algorithm
The parser main goes through directories according to the [layout described here][file_structure].
```Matlab
unique_file_ext = unique(file_exts)
for ext = unique_file_ext
    switch ext
        case {'.plx', '.pl2'}
            if spike_data
                plx_spike_parser
            else
                error('Not implemented')
            end
        case {'.rhd', '.rhs'}
            if spike_data
                error('Not implemented')
            else
                rh_parser
            end
        otherwise
            error('Write your own parser for desired file type')
    end
end
```
---
# Outputs
The output changes slightly depending on the data type (spike vs. continuous).  
1. See [spike parser][spike_parser] for more details on the output for spike analysis.  
2. See [continuous parser][continuous_parser] for more details on the output for continuous analysis.  


[psth_main]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/PSTH:-PSTH-Main
[labels]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Labels-CSV
[parser_config]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Parser-Config
[spike_parser]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Plexon-Spike-Parser
[continuous_parser]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Continuous-Parser
[file_structure]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Required-Set-Up#step-1-organizing-data
[required_setup]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Required-Set-Up