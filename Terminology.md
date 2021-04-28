# Purpose
In general, we want to describe a selection of data using precise words. While there is not a perfect word that can capture all the possibilities of what the data might be, we have settled on using set words universally in the codebase to help readability.

# Fixed Terminology
|Word         | Description |Possible Abbreviations|
|:-----------:|:----------:|:---------------------:|
|bin| temporal resolution of data |N/A|
|channel| Typically the physical channel from which data are collected (e.g. sigchannel for neural data or LFP) but can also be a population function (e.g. average firing rate across neurons, principal component, latent variable etc.|chan|
|region|Collection of channels that should be grouped together when doing an analysis (i.e.: LPFC, amygdala, hippocampus)|reg|

# Other Terminology
|Word         | Description |Possible Abbreviations|
|:-----------:|:----------:|:---------------------:|
|Feature| abstraction from the raw data that represent some variable of interest (e.g. firing rate of single neuron or power in a particular frequency band) Features can be endless, whatever variables the user creates from their data. Note that features can also be derived from population functions |feat|
|Pipeline| a user defined set of routines that is defined by stringing together multiple mains or writing their own main||
|main| A set of commands that allows the user to run a pre-defined data analysis routine||
