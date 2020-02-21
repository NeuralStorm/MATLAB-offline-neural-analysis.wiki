# Purpose
Given neuron spike times and event spike times, creates a relative response matrix with dimensionality Trials X (Neurons * Total bins) with a window from pre time to post time with bin size steps. The summation of the columns of the relative response matrix gives the overall PSTH for the each neuron across all trials. These are normalized by number of trials for each event.

# Algorithm
The PSTH is formatted by going through the following layers:  
```Matlab
event window = pre time: bin size (step): post time
for region = unique_regions
    for event = unique_events
        for neuron = unique_neurons
            for trial = trial_timestamps
                offset time = spike set - trial timestamp
                binned response = histcounts(offset time, event window)
            end
        end
    end
end
```
The pseudo code above shows how the code goes through and bins the data. In matlab, histcounts takes the event window as edges for the histogram. Each bin is inclusive on the left side and exclusive on the right ( (] ), except for the last bin which is inclusive on both sides ( () ). The relative response matrix is build trial by trial as the code iterates in alphabetical order of events and then chronological order of trials. The PSTH is defined as the sumation of the columns (the sum of all bins across all trials) and is normalized by the number of total events during the organization.

# Input
* event_ts: total trials X 2 double organized in chronological order of events
  * Column 1: event label (int)
  * Column 2: event timestamp
* labeled_neurons: Struct with fields for each region in the dataset. The units are organized by regions and the raw information for the region units is stored in a cell array for each region.   

## Example Struct
### labeled_neurons =   
1x1 struct with (# of region) fields:  
  * left: (# of units) x 6 cell array  
  * right: (# of units) x 6 cell array  
### labeled_neurons.right =
|Unit Name|Region Name| Region Value|Unit Timestamps|Recording Date|Notes|
|:-------:|:---------:|:-----------:|:-------------:|:------------:|:---:|
|sig001a|right|1|# timestamps x 1 double array|112015|Good SNR|
|&#8942;|&#8942;|&#8942;|&#8942;|&#8942;|&#8942;|
|sig015a|right|1|# timestamps x 1 double array|112015|Bad SNR|
### labeled_neurons.left =
|Unit Name|Region Name| Region Value|Unit Timestamps|Recording Date|Notes|
|:-------:|:---------:|:-----------:|:-------------:|:------------:|:---:|
|sig016a|left|2|# timestamps x 1 double array|112015|Good SNR|
|&#8942;|&#8942;|&#8942;|&#8942;|&#8942;|&#8942;|
|sig032a|left|2|# timestamps x 1 double array|112015|Bad SNR|
-----
* bin_size: Determines how big the bin will be when binning the neuron spike times in event window.
* pre_time: Determine how long of a window to take before event onset.
* post_time: Determine how long of a window to take after event onset.
* wanted_events: Array of events that you want to analyze. Must match event labels in event_ts. If left empty, takes all events in event_ts.
* trial_range: Determines what trials to be used when creating the PSTH. If left empty, it uses all trials.
# Output
* event_struct: Struct with the following fields:
  * all_events: Cell array with dimensions events x 2. Column 1 contains event labels while column 2 contains a cell array with sorted timestamps for given event.
  * region_name(s): region name is determined by the label_neurons.m function which reads and labels channels based on the labels csv file. This region field is a nested struct with the following fields:  
    * relative_response: Matrix with dimension: trials x (neurons * total bins)
    * event_label: Nested struct with the following fields:
      * relative response: Matrix with dimension: event trials x (neurons * total bins)
      * norm_pre_time_activity:
      * norm_post_time_activity:
* event_ts: Will likely be removed soon. Same event_ts as the input.
* event_strings: Will likely be removed soon. Automated event labels. (Let's say you had 1 as an event, this will be formatted as event_1)