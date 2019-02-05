# Purpose
This is effectively the master function that controls what happens with the raw data and what forms of analysis are ran for it. On the first batch analysis, you must run `parser.m` and `label_neurons.m` to extract out the details from the original .plx files.

# Parameters

## Input Parameters
None, instead you tweak the parameters inside of `main.m`.

## Global Parameters
These parameters are unique to `main.m` alone and does not apply to the other functions. These control the parameters for each step of the analysis that you are running.

- bin_size - sets the bin size for the PSTH
- pre_time - time window before the event, pre and post times do not have to be equal
- post_time - time window after event, pre and post times do not have to be equal
- ignored_animals - Give exact name of directory inside of data directory that you want skipped

## Parser Parameters
- total_trials - How many times an event was repeated going to be depricated (still used in neural_trajectories)
- total_events - Tells the code how many events to look for
- trial_lower_bound - Acts as a lower bound when finding events in the parser. Event channels with less than the lower bound will be skipped.
- is_non_strobed_and_strobed - Used to tell the parser if there is both strobed and non strobed animals in the animal set.  
If animal set is only strobed -> will use strobed event values  
If animal set is only non-strobed -> will use event channel to label events
- event_map - Used to map non strobbed animal events to strobed event values -> assumes event channels are in categorical order

## Format PSTH Parameters
- wanted_events - If left empty, wanted_events will default to all events above lower threshold. To select specific events, you must know the specific channel the event happened in
- trial_range - Inclusive Range, if left empty it will use all available event. Otherwise, it will cut all trials outside of the range. ex: [1 300] would look at trials 1 through 300 and ignore any trials afterwards

# Output parameters
This function does not explicitly output anything, but the functions that you call will have various outputs and saved files. Please see the representative documentation for each function call.