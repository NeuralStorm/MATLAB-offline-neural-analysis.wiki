# Welcome to the MATLAB-Offline-neural-analysis wiki!
Here you will find a brief overview of the codebase and the expected direction the codebase will be heading.
It is important to remember that this library is still being actively worked on and some of these functions will change in the future.

# Matlab
Since this codebase is all in Matlab, we can only provide guarantees that the codebase will work in Matlab 2019+. Some of the functions used require functionality that was written in 2019 and would have to be changed if trying to use an older version of Matlab. The entire config gui requires 2019 and cannot be salvaged in older versions of Matlab.

## Current Scope:
There are currently two main pipelines for analysis: (1) receptive field analysis or (2) neural trajectory analysis. This flow is determined by running either `psth_main` or `mnts_main` in matlab. The parameters used for the analyses are determined by config files [(See Config Wiki).](https://github.com/Neurorobtics/Tilt-Project/wiki/Config-CSV#config)
Please see the [references page](https://github.com/Neurorobtics/Tilt-Project/wiki/References) for papers. Note that the config file for psth_main or mnts_main are different.

![Analysis Pipeline](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/blob/master/images/analysis_flowchart.png)

##  psth_main (PSTH - Peri-stimulus Time Histogram)
The receptive field analysis pipeline uses psth_main to control data analysis routines that essentially assess the 'receptive field' (or tuning curve) of single cells including the neural variance, allows one to calculate the mutual information between these cells and the information calculated using the PSTH based method  Here is a broad overview of what the PSTH main can do. Please see the [PSTH main page](https://github.com/Neurorobtics/Tilt-Project/wiki/PSTH:-PSTH-Main) for more details.

1. parse_files: extract data from your raw data files (e.g. plx/pl2 files) and create a .mat file for the data
2. label_channel: add metadata to your newly created .mat data files
3. create_psth: format the data in the PSTH format for further analysis
3. rf_analysis: identify neurons with a significant responses to an event and finds attributes of that response 
4. make_psth_graphs: make graphs of the single neurons PSTHs for sanity checks
5. nv_analysis: calculate the normalized variance of the firing rate in a window across trials during a single session
6. psth_classifier: classify trial by creating PSTH templates from trial averages using leave one out and calcuilates synergy and redundancy (e.g.)
  a. bootstrapper_psth: shuffle trial labels to find random information in classifier  
 7. mutual_analysis: Spike and timing entropy, mutual information, and synergy redundancy

## Multineuron Time Series (MNTS)
1. Parsing the raw data
2. MNTS formatter: Format data into MNTS format
3. Component Analysis (PCA and/or ICA)  

Once the component analysis is complete, the data is reformatted into the PSTH format again so that the resulting components can also go through the PSTH analysis.  

1. Receptive Field: Checks for significant response and finds attributes of response if significant
2. PSTH grapher: Graphs PSTHs for sanity checks
3. Normalized Variance: Looks at how variance of background firing rate changes across sessions
4. PSTH Classifier: Classifies trial by creating PSTH templates from trials using leave one out  
  a. PSTH bootstrapper: Shuffles trial labels to find random info in classifier  
  b. Synergy redundancy: Difference between population and sum of positive mutual info from components of population
5. Information analysis: Spike and timing entropy, mutual information, and synergy redundancy

## Envisioned scope for batch analysis and directions
1. SEP analysis: Coming soon
2. Kalman Filter: In development
3. Weiner Filter: TBD