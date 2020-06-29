# Adding dependencies in Matlab
## GUI Set up
This will permanently keep the dependency on Matlab's path so that you do not have to add it every time you start Matlab.
1. Download the given dependency onto your computer.
2. Open Matlab and go to the home tab.
3. Find the "Set Path" button under home and add the directory with the dependency to Matlab's path.
4. Click save

## Terminal Set up
1. Download the given dependency onto your computer.
2. Use Matlab's `addpath` function to add the dependency to that instance of Matlab

# Current dependencies
## EEGLab
In order to run ICA, we use the runica() function provided by EEGlab. You can get EEGlab [here](https://sccn.ucsd.edu/eeglab/index.php).

## Scrollsubplot
The scrollsubplot is required to make the region plots that contain all the channels' psth in a single .fig file. You can either: 1) Always keep make_subplot as false or 2) Download and add [scrollsubplot.m](https://www.mathworks.com/matlabcentral/fileexchange/7730-scrollsubplot) to Matlab's  path.

## Matlab Offline Files SDK
Used to parse spike times and wave forms out of plexon file formats in the parser_main. Already included in the codebase, but this dependency can also be found [here](https://plexon.com/software-downloads/#software-downloads-SDKs) under OmniPlex and Map offline.