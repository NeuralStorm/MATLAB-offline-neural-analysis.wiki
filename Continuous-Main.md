# Purpose
This analysis pipeline was created to process and analyze continuous neural data. Current abilities of this pipeline include: 
* Filter continuous data
* Generate / plot sensory evoked potentials (SEPs)
* Auto-Analysis of SEPs 
* Manual Analysis of SEPs via graphic user interface (sep_gui)
* Spike extraction from continuous data

# Requirements 
* Parsed continuous data is stored in the [project / parsed_continuous](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/File-Layout) directory. See [Parser Main](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Parser-Main) for instructions. 
* A Labels file for each animal is stored in the [project](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/File-Layout) directory. See [Labels CSV](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Labels-CSV) for instructions. 
* A configured [continuous_config.csv](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Continuous-Config) file located in the [project](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/File-Layout) directory. This csv file will dictate what functions the continuous_main.m function will use in the analysis pipeline, and what parameters will be used for these functions. 

# Run
* Launch continuous_main.m in Matlab
* Select the [project](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/File-Layout) directory 

# Analyses Flowchat
![Continuous Data Flowchart](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/blob/master/images/continuous_main_flowchart.png)

# Analyses Pathway Details