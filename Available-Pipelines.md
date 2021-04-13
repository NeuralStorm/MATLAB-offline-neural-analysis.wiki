# Main Pipelines
## Questions  
* Where does shannon info theory fit? Does it have a separate main?

## Receptive Field

### Purpose
Run data through receptive field analysis and normalized variance. If clustering is selected, the receptive field main will isolate clusters and output to a separate csv.

### How to run
Run in Matlab terminal `recfield_main()`. Requires the config file `recfield_config.csv`

### Output CSVs
* *_receptive_field_results.csv
* *_cluster_analysis_results.csv  
where * = psth, pca, or ica


## PSTH Classification

### Available mains
* `bootstrap_classifier_main()`
* `window_classify_main()`
* `dropping_classifier_main()`

### Purpose
A variety of different mains are required for PSTH classification. Bootstrapping, window, and channel dropping analyses mains are provided. To do a bin analysis the user must manually manipulate the bin sizes accordingly for their data.
