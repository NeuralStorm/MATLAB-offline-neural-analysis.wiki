```bash
Project_ABC
    ├──Raw
    |    ├──ABC001
    |    |    ├──*.plx
    |    |    ├──ABC001_labels.csv
    |    ├──ABC###
    |    |    ├──*.plx
    |    |    └──ABC###_labels.csv
    ├──Parsed
    |    ├──ABC001
    |    ├──ABC###
    ├──PSTH
    |    ├──ABC001
    |    |    └──*.mat
    |    ├──ABC###
    |    |    ├──*.mat
    |    |    ├──receptive_field
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    |    ├──classifier
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    |    ├──normalized_variance
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    |    ├──mutual_information
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    |    ├──psth_graphs
    |    |    └──ABC###_log.csv
    |    ├──selected_data_log
    |    |    ├──ABC001_selected_data.csv
    |    |    └──ABC###_selected_data.csv
    |    ├──psth_config_log.csv
    |    ├──receptive_field_results.csv
    |    ├──normalized_variance_results.csv
    |    ├──pop_classifier_results.csv
    |    └──unit_classifier_results.csv
    ├──MNTS
    |    ├──ABC001
    |    |    └──*.mat
    |    ├──ABC###
    |    |    ├──*.mat
    |    |    ├──PCA
    |    |    |    ├──*.mat
    |    |    |    ├──ABC###_log.csv
    |    |    |    ├──PSTH
    |    |    |    |    ├──ABC001
    |    |    |    |    |    └──*.mat
    |    |    |    |    ├──ABC###
    |    |    |    |    |    ├──*.mat
    |    |    |    |    |    ├──receptive_field
    |    |    |    |    |    |    ├──*.mat
    |    |    |    |    |    |    └──ABC###_log.csv
    |    |    |    |    |    ├──classifier
    |    |    |    |    |    |    ├──*.mat
    |    |    |    |    |    |    └──ABC###_log.csv
    |    |    |    |    |    ├──normalized_variance
    |    |    |    |    |    |    ├──*.mat
    |    |    |    |    |    |    └──ABC###_log.csv
    |    |    |    |    |    ├──mutual_information
    |    |    |    |    |    |    ├──*.mat
    |    |    |    |    |    |    └──ABC###_log.csv
    |    |    |    |    |    ├──psth_graphs
    |    |    |    |    |    └──ABC###_log.csv
    |    |    |    |    ├──psth_config_log.csv
    |    |    |    |    ├──receptive_field_results.csv
    |    |    |    |    ├──normalized_variance_results.csv
    |    |    |    |    ├──pop_classifier_results.csv
    |    |    |    |    └──unit_classifier_results.csv
    |    |    ├──ICA
    |    |    ├──GPFA
    |    |    └──selected_data_log
    |    |    |    ├──ABC001_selected_data.csv
    |    |    |    └──ABC###_selected_data.csv
    ├──SEP
    |    ├──ABC001
    |    |    └──*.mat
    |    ├──ABC###
    |    |    ├──*.mat
    ├──selected_data
    |    ├──ABC001_selected_data.csv
    |    └──ABC###_selected_data.csv
    ├──parser_config.csv
    ├──psth_config.csv
    └──sep_config.csv
```