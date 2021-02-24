# Purpose
PSTH_Main will classify each trial with a leave one out process to create event templates. Then, it will take the Euclidean distance for each bin between the event template and the trial template. The minimum distance found from taking the Euclidean distance from each event template is the classified event. This process can then be bootstrapped to find the random information and correct the information found from the confusion matrix generated from the classification process.

# Output
## PSTH Classification Information CSV Files
This process generates a file named 'psth_unit_classification_info.csv' and 'psth_pop_classification_info.csv'. The variables used in these csv files and their descriptions are listed in the following table.

|Variable Name| Description | 
|:-----------:|:----------:|
|record session||
