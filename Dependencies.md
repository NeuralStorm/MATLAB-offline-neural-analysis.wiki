# Adding Dependencies in Matlab

Add required dependencies using the GUI Set up or Terminal Set up.

## GUI Set up
Note: This will permanently keep the dependency on Matlab's path so that you do not have to add it every time you start Matlab.
1. Download/Install the given dependency onto your computer.
   - For example, to download the Moxon Lab Matlab-offline-neural-analysis codebase from Github, navigate to the [repository](https://github.com/moxon-lab-codebase/MATLAB-offline-neural-analysis), select the green download 'Code' button, select "Download ZIP", and then "Extract All" files once the download is complete.
2. Add the dependency to the path. 
   - In the "Environment" section of the Matlab "Home" tab, select "Set Path", select "Add Folder"/"Add with Subfolders".  
   - For example, to add the Matlab-offline-neural-analysis codebase, select "Set Path", then "Add with Subfolders", and select the location where you saved the extracted files, and select "save".

## Terminal Set up
1. Download the given dependency onto your computer.
2. Use Matlab's `addpath` function to add the dependency to that instance of Matlab

# Required Dependencies
## Required Matlab Packages
1. [Parallel Computing Toolbox](https://www.mathworks.com/products/parallel-computing.html)  
This is used to help speed up slower portions of the code by using parallel processing. Examples of where parallel processing is used are in the psth classifier for bootstrapping, most graphing programs, and filtering.
2. [Curve Fitting Toolbox](https://www.mathworks.com/products/curvefitting.html)  
This allows for the smooth function to be called as well as other various regression functions to be used.
3. [Signal Processing Toolbox](https://www.mathworks.com/products/signal.html)  
This is used for filtering functions such as butterworth.
## EEGLab
In order to run ICA, we use the runica() function provided by [EEGlab.](https://www.mathworks.com/matlabcentral/fileexchange/56415-eeglab?s_tid=srchtitle) 

## Scrollsubplot
The scrollsubplot is required to make the region plots that contain all the channels' psth in a single .fig file. You can either: 1) Always keep make_subplot as false or 2) Download and add [scrollsubplot.m](https://www.mathworks.com/matlabcentral/fileexchange/7730-scrollsubplot) to Matlab's  path.

~~## Matlab Offline Files SDK
Used to parse spike times and wave forms out of plexon file formats in the parser_main. Already included in the codebase, but this dependency can also be found [here](https://plexon.com/software-downloads/#software-downloads-SDKs) under OmniPlex and Map offline.~~
***

***
