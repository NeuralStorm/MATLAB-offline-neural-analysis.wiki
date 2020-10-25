# Purpose
The purpose of the codebase parser is to read in neural data recorded from various recording systems, and save that data in MATLAB format (.mat file) structured in a way that can be utilized in the rest of the codebase. This initial parsing step is required for all recordings to use the rest of the codebase. Currently, the parser supports the following file types: 
  * Spike Time Data from **Plexon .plx and .pl2 files** (continuous data in this format to be added in a future version)
  * Continuous Data from **Intan .rhd and .rhs files**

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
# Inputs and Outputs
## Input
There are no input parameters when calling the parser main. Instead, it requires the following two files (ABC = project id, ### = animal id):  
1. ABC###_labels.csv  
  a. See [labels csv for more details][labels]  
2. ABC###_parser_config.csv  
  a. See [parser config for more details][parser_config]  
## Output
The output changes slightly depending on the data type (spike vs. continuous).  
1. See [spike parser][spike_parser] for more details on the output for spike analysis.  
2. See [continuous parser][continuous_parser] for more details on the output for continuous analysis.  


[psth_main]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/PSTH:-PSTH-Main
[labels]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Labels-CSV
[parser_config]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Parser-Config
[spike_parser]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Plexon-Spike-Parser
[continuous_parser]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Continuous-Parser
[file_structure]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Required-Set-Up#step-1-organizing-data