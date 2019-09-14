# Purpose
* Display averaged sep figure for each channel, with peaks, windows, and threshold labeled in the figure.
* Allow users to add, change, and delete peaks manually (3 peaks maximum currently).
* Save all of the changes to the loaded .mat file.
# Interface introduction

# File list
* sep_gui.fig: the interface showing sep for one specific channel, with function for adding, changing, and deleting peaks;
* sep_gui.m: the main file controlling all functions in the gui
* all_channels_sep.fig: the interface showing sep from all channels
* all_channels_sep.m: containing scroll_subplot function and click event
* plot_sep_gui.m: plotting the sep for one channel in sep_gui.fig, with peaks, thresholds, windows, and information for peaks
* subplot_sep_gui.m: sub plotting the sep for one specific channel in all_channels_sep.fig. This function needs using multiple times to subplot every channel.
* sort_peaks.m: arrange peaks in ascending order according to the peak latency
* find_universal_peaks.m: find the maximum and minimum peaks in sep among all channels
* check_check.m: set the status of checkboxes in the "change/delete peaks" panel
* add_check.m: set the status of checkboxes in the "add peaks" panel


 