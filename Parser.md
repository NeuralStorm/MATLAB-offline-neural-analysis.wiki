# Purpose
To take a plx or pl2 file and extract out the relevant information needed for later analysis. The goal of this function is to extract out the bare minimum information needed to start the analysis. This parser can be swapped out with other parsers as long as the end output matches the expected structure and names of the output.

# TODO
- Remove tscounts and evcounts from output
- Add switch to control parse call based on file extension (ex: intrans parser) to make it easier to add new parsers
- Move file handling out of function and only pass in current file path

# Input
- dir_path: Path to directory with files to extract info from
- animal_name: Name of animal that the data is coming from
- total_trials: Number of trials per event. Only used to help remove duplicate event timestamps
- total_events: Number of total events. Only used to help isolate out the number of event channels and to reduce duplicate event timestamps
- trial_lower_bound: Lowest expected number of trials. Used to help filter out event channels in plexon files
- is_non_strobed_and_strobed: Used if plexon files are a mix of strobed and non strobed recordings
- event_map: Maps the strobed events to the non strobed event labels in event_ts

# Output
- event_ts: 2x(trials*events) double array. Column one contains the numerical event channel label and column 2 contains the timestamp for the label in the corresponding row. This is sorted to be in chronological order.
- neuron_map: 2x(total units) cell array. Column 1 contains the unit label while column 2 is a nested array of all the unit timestamps corresponding to the label in the same row.
- total_neurons: Total number of units in the neuron_map