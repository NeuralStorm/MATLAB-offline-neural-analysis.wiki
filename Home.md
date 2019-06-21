# Welcome to the Tilt-Project wiki!
Here you will find brief explanations of each of the functions, the parameters expected, data formats expected, and the outputs of each function.
It is important to remember that this library is still being actively worked on and a lot of these functions will likely drastically change in the future. This library is in a crude form right now.
## Envisioned scope for batch analysis and directions

## Current Scope:
1. Main: Controls analysis flow
2. Parser: Parses .plx and .pl2 into expected data structures
3. PSTH formatter: Format data into PSTH format
4. PSTH grapher: Graphs PSTHs for sanity checks
5. Receptive Field: Checks for significant response and finds attributes of response if significant
6. Normalized Variance: Looks at how variance of background firing rate changes across sessions
7. PSTH Classifier: Classifies trial by creating PSTH templates from trials using leave one out
8. PSTH bootstrapper: Shuffles trial labels to find random info in classifier
