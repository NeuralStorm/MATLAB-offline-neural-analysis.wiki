# Welcome to the Tilt-Project wiki!
Here you will find a brief overview of the codebase and the expected direction the codebase will be heading.
It is important to remember that this library is still being actively worked on and a lot of these functions will likely drastically change in the future.
## Envisioned scope for batch analysis and directions
1. GPFA: Basic wrapper
2. PCA: See origin/real_trajedy for implementation
3. ICA: TBD
4. Kalman Filter: TBD
5. Weiner Filter: TBD

## Current Scope:
1. Main: Controls analysis flow
2. Parser: Parses .plx and .pl2 into expected data structures
3. PSTH formatter: Format data into PSTH format
4. PSTH grapher: Graphs PSTHs for sanity checks
5. Receptive Field: Checks for significant response and finds attributes of response if significant
6. Normalized Variance: Looks at how variance of background firing rate changes across sessions
7. PSTH Classifier: Classifies trial by creating PSTH templates from trials using leave one out  
  a. PSTH bootstrapper: Shuffles trial labels to find random info in classifier  
  b. Synergy redundancy: Difference between population and sum of positive mutual info from components of population
8. Information analysis: Spike and timing entropy, mutual information, and synergy redundancy
