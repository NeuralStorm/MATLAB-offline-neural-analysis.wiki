```bash
Project_ABC
    ├──Raw
    |    ├──ABC001
    |    |    ├──*.plx
    |    |    └──ABC001_labels.csv
    |    ├──ABC###
    |    |    ├──*.plx
    |    |    └──ABC###_labels.csv
    |    └──parser_config_log.csv
    ├──Parsed
    |    ├──ABC001
    |    |    ├──*.mat
    |    |    └──ABC001_labels_log.csv
    |    ├──ABC###
    |    |    ├──*.mat
    |    |    └──ABC001_labels_log.csv
    |    └──parser_config_log.csv
    ├──PSTH
    |    ├──ABC001
    |    |    ├──*.mat
    |    |    └──ABC001_log.csv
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
    |    ├──receptive_field_results.csv
    |    ├──normalized_variance_results.csv
    |    ├──pop_classifier_results.csv
    |    ├──unit_classifier_results.csv
    |    └──psth_config_log.csv
    ├──MNTS
    |    ├──ABC001
    |    |    ├──*.mat
    |    |    └──ABC001_log.csv
    |    ├──ABC###
    |    |    ├──*.mat
    |    |    ├──PCA
    |    |    |    ├──*.mat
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
    |    |    |    |    ├──receptive_field_results.csv
    |    |    |    |    ├──normalized_variance_results.csv
    |    |    |    |    ├──pop_classifier_results.csv
    |    |    |    |    ├──unit_classifier_results.csv
    |    |    |    |    └──psth_config_log.csv
    |    |    |    └──ABC###_log.csv
    |    |    ├──ICA
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    |    ├──GPFA
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    |    └──selected_data_log
    |    |    |    ├──ABC001_selected_data.csv
    |    |    |    └──ABC###_selected_data.csv
    |    └──mnts_config_log.csv
    ├──SEP
    |    ├──ABC001
    |    |    ├──*.mat
    |    |    └──ABC001_log.csv
    |    ├──ABC###
    |    |    ├──*.mat
    |    |    ├──filtered
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    |    └──sep_analysis
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    |    └──ABC###_log.csv
    |    └──selected_data_log
    |    |    ├──ABC001_selected_data.csv
    |    |    └──ABC###_selected_data.csv
    |    └──sep_config_log.csv
    ├──selected_data
    |    ├──ABC001_selected_data.csv
    |    ├──ABC###_selected_data.csv
    ├──parser_config.csv
    ├──psth_config.csv
    └──sep_config.csv
```