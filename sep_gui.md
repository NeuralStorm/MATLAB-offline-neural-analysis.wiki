# Purpose
* Display averaged sep figure for each channel, with peaks, windows, and threshold labeled in the figure.
* Allow users to add, change, and delete peaks manually (3 peaks maximum currently).
* Save all of the changes to the loaded .mat file.
# Interface introduction
## File loading
Load the .mat file produced by sep_main "Sep_analysis" section.  After loading, the sep of the first channel will pop up.
## Preview interface
Show sep from all channels.
* Drag the scrollbar at the right to view all channels.
* Click on the **blank part** of one figure to switch to this channel.
* Right-click on the blank gap to choose the scale (universal/specified).  
## Operation interface
Conduct changing, deleting or adding peaks and save the changes in the loaded .mat file. The value and latency are shown on the left of the figure.
* Click on the "Prev" or "Next" button to switch the channel one by one.
* Steps for changing peaks:
  * Click the checkbox in the "Change peaks" panel to choose the peak to be changed.
  * Click on the sep curve to select one point.
  * Click the button "click to change peak" in the "Change peaks" panel to move the peak mark to the selected point.
* Steps for deleting peaks:
  * Click the checkbox in the "Change peaks" panel to choose the peak to be changed.
  * Click the button "click to delete peak" in the "Change peaks" panel to remove this selected peak mark.
* Steps for adding peaks:
  * Click the checkbox in the "Add peaks" panel to choose the peak type to be added (3 peaks maximum).
  * Click on the sep curve to select one point.
  * Click the button "click to add a new peak" in the "Add peaks" panel to add a peak mark on the selected point.
* Save all changes to the loaded .mat file by clicking "Save Changes" button. The preview interface will refresh itself as well.
* Discard all changes made after the last saving by clicking "Discard changes" button.
* Add notes to the current channel in the textbox at the bottom.
* Load new .mat files by clicking "Load New Files" button. The preview interface will refresh itself simultaneously.

## Notes
* While the preview interface is still refreshing (usually after saving, loading new files or changing the scale), any operation will be invalid.
* After selecting one point on the sep curve, users can move the position by hitting the left/right arrow on the keyboard to find the peak.
* Attention: besides the sep curve, other lines in the figure also have the responses to the click event. As a result, users should be careful when trying to select the point on the curve.
* Users don't need to save the changes for every channel. Changes will be saved in a buffer temporarily so that users can switch to different channels without worrying about losing the changes. Changes will be saved in the .mat file at three places: 
  * 1) when clicking on the "Save Changes" button; 
  * 2) when loading a new file by clicking the "Load New Files" button;
  * 3) when closing the Operation interface
* Please do not close any of these two interfaces before finishing your work. 

# File list
* sep_gui.fig: the interface showing sep for one specific channel, with function for adding, changing, and deleting peaks
* sep_gui.m: the main file controlling all functions in the gui
* all_channels_sep.fig: the interface showing sep from all channels
* all_channels_sep.m: containing scroll_subplot function and click event on the preview interface
* plot_sep_gui.m: plotting the sep for one channel in sep_gui.fig, with peaks, thresholds, windows, and information for peaks
* subplot_sep_gui.m: sub plotting the sep for one specific channel in all_channels_sep.fig. This function needs using multiple times to subplot every channel.
* sort_peaks.m: arrange peaks in ascending order according to the peak latency
* find_universal_peaks.m: find the maximum and minimum peaks in sep among all channels
* check_check.m: set the status of checkboxes in the "change peaks" panel
* add_check.m: set the status of checkboxes in the "add peaks" panel


 