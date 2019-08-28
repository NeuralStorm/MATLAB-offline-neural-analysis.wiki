# Purpose
This is the main function that transforms the raw data to sep data. It includes the parser, filter, slicing, and analysis. Below you can find the function of every part and parameters that you can set in the config file.

# Function introduction
## Parser
### Instruction
* The function of the parser is to extract key information from .rhd and .rhs file. It will detect the file type and choose the corresponding parsing function.
* To begin the processing, a data structure like the example layout in "Getting started" must be followed.
* Parsing depends on the reading function from Intan company(read_Intan_RHD2000_file.m and read_Intan_RHS2000_file.m).
### Input
* animal_name
* animal_path
### Output
* board_band_map: Cell type. The first column is the channel name. The second column is the complete board band data of this channel.
* board_adda_map: Cell type. The first column is the channel name. The second column is the ad/da data.(ad for rhd. file and da rhs. file)
* board_dig_in_data: This contains the stimulus information during the whole recording.
* t_amplifier: timestamp
* sample_rate: sample_rate