# Purpose
The config file sets the parameters that are read in the `mnts_main` function and controls the analysis pipeline. Each row is for a given directory while the columns contain the values. The first row contains all of the parameter names (aka the csv headers).

The config file needs to be present in the project directory along with the labels file. The configuration file is loaded and stored in a table using the import_config function.

Below you will find a table of the variables, the expected types, a brief description, and where the variables are used. More information can be found within each function's wiki. An example CSV is posted below the table.

# Filename convention
In order for the `mnts_main` to find the proper config file, it will look at the project directory files for a `mnts_config.csv` file. If there are more than one `mnts_config.csv` files, it will through an error since it cannot choose which file is the correct file to use.

ex: `mnts_config.csv`

# Config Example Layout