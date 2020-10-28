# Purpose
Apply labels to electrodes to group relevant data during the analysis pipeline.

## Filename Convention
ABC###_labels.csv where ABC = project id and ### = animal id

## Summary
Electrodes may be planted in different locations or layers in the brain and labels provides a way to organize the groups of electrodes. There needs to be a label file for each animal directory located in the project root directory.  

The labels file must include the 7 following columns:
1. sig_channels: Name of the signal channels in the recording file. The file must contain the <u>**complete list of channels for a given recording session**</u>
2. selected_channels: Boolean column that controls which channels are used to create data structures and analysis.
3. user_channels: Arbitrary way to sort channels defined by user. This order can be used to control plotting of SEPs in the [continuous pipeline][continuous_main].
4. label: Assigned label for each channel. This label is used to group together relevant electrodes throughout the analysis pipeline.
5. label_id: Assigned label id number. This number is a mapping for the label string to be used in statistical software 
6. recording_session: Used to track and sort channels and labels across multiple recording sessions.
7. recording_notes: Notes on channels for the given recording session.

The labels file is first loaded in when a data file is being converted into the .mat format for further processing in the `parser_main`. If there are labels that are in the recording file that are not in the labels file an error will be thrown with the list of missing channels for the recording session. The `selected_channels` is not applied in the `parser_main`, but is used in the subsequent mains when the data is organized and analyzed.

## Example labels.csv:

|sig_channels|selected_channels|user_channels|label|label_id|recording_session|recording_notes|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|sig001a|1|sig001a|Right|1|1|Blah|
|&#8942;|&#8942;|&#8942;|&#8942;|&#8942;|&#8942;|&#8942;|
|sig064d|0|sig064|Left|2|1|Blah|
|sig001a|1|sig001|Right|1|2|Blah|
|&#8942;|&#8942;|&#8942;|&#8942;|&#8942;|&#8942;|&#8942;|
|sig064d|1|sigg064|Left|2|2|Blah|

[continuous_main]: https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis/wiki/Continuous-Main