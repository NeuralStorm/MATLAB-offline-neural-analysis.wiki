# Welcome to the Tilt-Project wiki!
Here you will find a brief overview of the codebase and the expected direction the codebase will be heading.
It is important to remember that this library is still being actively worked on and a lot of these functions will likely drastically change in the future.
## Envisioned scope for batch analysis and directions

1. Kalman Filter: TBD
2. Analysis window inside of event window for PSTH analysis: TBD
3. SEP analysis: TBD
4. Weiner Filter: TBD

## Current Scope:
After parsing out the raw data from .plx/.pl2 files and labeling the associated channels with the desired labels, the data can flow through either a histogram or component analysis. This flow is determined by running either `psth_main` or `mnts_main` in matlab. The parameters used for the analysis are determined by the config file [(See Config Wiki).](https://github.com/Neurorobtics/Tilt-Project/wiki/Config-CSV#config)

### Peri-stimulus Time Histogram (PSTH)
1. PSTH formatter: Format data into PSTH format
2. Receptive Field: Checks for significant response and finds attributes of response if significant
3. PSTH grapher: Graphs PSTHs for sanity checks
4. Normalized Variance: Looks at how variance of background firing rate changes across sessions
5. PSTH Classifier: Classifies trial by creating PSTH templates from trials using leave one out  
  a. PSTH bootstrapper: Shuffles trial labels to find random info in classifier  
  b. Synergy redundancy: Difference between population and sum of positive mutual info from components of population
6. Information analysis: Spike and timing entropy, mutual information, and synergy redundancy

### Multineuron Time Series (MNTS)
1. MNTS formatter: Format data into MNTS format
2. Component Analysis (PCA and/or ICA)  

Once the component analysis is complete, the data is reformatted into the PSTH format again so that the resulting components can also go through the PSTH analysis.  

1. Receptive Field: Checks for significant response and finds attributes of response if significant
2. PSTH grapher: Graphs PSTHs for sanity checks
3. Normalized Variance: Looks at how variance of background firing rate changes across sessions
4. PSTH Classifier: Classifies trial by creating PSTH templates from trials using leave one out  
  a. PSTH bootstrapper: Shuffles trial labels to find random info in classifier  
  b. Synergy redundancy: Difference between population and sum of positive mutual info from components of population
5. Information analysis: Spike and timing entropy, mutual information, and synergy redundancy