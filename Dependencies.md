# Matlab Offline Files SDK
The offline SDK is necessary for parser.m to extract out the information from the original .plx files. Currently this dependency is included in the repository so all you have to do is make sure that the Matlab Offline Files SDK directory is set on the path. This dependency can also be found [here](https://plexon.com/software-downloads/#software-downloads-SDKs).

# EEGLab
In order to run ICA, we use the runica() function provided by EEGlab. You can get EEGlab [here](https://sccn.ucsd.edu/eeglab/index.php).

# Scrollsubplot
The scrollsubplot is required to make the region plots that contain all the channels' psth in a single .fig file. You can either: 1) Always keep make_subplot as false or 2) Download and add [scrollsubplot.m](https://www.mathworks.com/matlabcentral/fileexchange/7730-scrollsubplot) to Matlab's  path.

# NeuroToolbox
TBD