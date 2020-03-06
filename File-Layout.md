```bash
Project_ABC
    ├──ABC001_labels.csv
    ├──ABC###_labels.csv
    ├──parser_config.csv
    ├──psth_config.csv
    ├──sep_config.csv
    ├──raw
    |    ├──ABC001
    |    |    └──*.plx
    |    ├──ABC###
    |    |    └──*.plx
    ├──parsed
    |    ├──ABC001
    |    |    ├──*.mat
    |    |    └──ABC001_labels_log.csv
    |    ├──ABC###
    |    |    ├──*.mat
    |    |    └──ABC001_labels_log.csv
    |    └──parser_config_log.csv
    ├──psth
    |    ├──data
    |    |    ├──ABC001
    |    |    |    ├──*.mat
    |    |    |    └──ABC001_log.csv
    |    |    ├──ABC###
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    ├──rec_field
    |    |    ├──ABC001
    |    |    |    ├──*.mat
    |    |    |    └──ABC001_log.csv
    |    |    ├──ABC###
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    ├──classifier
    |    |    ├──ABC001
    |    |    |    ├──*.mat
    |    |    |    └──ABC001_log.csv
    |    |    ├──ABC###
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    ├──normalized_variance
    |    |    ├──ABC001
    |    |    |    ├──*.mat
    |    |    |    └──ABC001_log.csv
    |    |    ├──ABC###
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    ├──mutual_info
    |    |    ├──ABC001
    |    |    |    ├──*.mat
    |    |    |    └──ABC001_log.csv
    |    |    ├──ABC###
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    ├──psth_graphs
    |    ├──receptive_field_results.csv
    |    ├──normalized_variance_results.csv
    |    ├──pop_classifier_results.csv
    |    ├──unit_classifier_results.csv
    |    └──psth_config_log.csv
    ├──MNTS
    ├──filtered
    |    ├──filtered_data
    |    |    ├──ABC001
    |    |    |    ├──*.mat
    |    |    |    └──ABC001_log.csv
    |    |    ├──ABC###
    |    |    |    ├──*.mat
    |    |    |    └──ABC###_log.csv
    |    ├──sep_sliced
    |    |    ├──data
    |    |    |    ├──ABC001
    |    |    |    |    ├──*.mat
    |    |    |    |    └──ABC001_log.csv
    |    |    |    ├──ABC###
    |    |    |    |    ├──*.mat
    |    |    |    |    └──ABC###_log.csv
    |    |    ├──sep_analysis
    |    |    |    ├──ABC001
    |    |    |    |    ├──*.mat
    |    |    |    |    └──ABC001_log.csv
    |    |    |    ├──ABC###
    |    |    |    |    ├──*.mat
    |    |    |    |    └──ABC###_log.csv
    |    └──sep_analysis_results.csv
```