# Purpose
To determine if a response is significant or not and if the response is significant, to give the first, last, and peak latencies, response magnitude, peak magnitude, and other measures of interest about the response.

# Algorithm
```m
event window = pre time: bin size (step): post time
For each region:
    For each event:
        For each spike set:
            smooth_pre_psth = smooth(pre_psth)
            smooth_post_psth = smooth(post_psth)
            threshold = avg(smooth_pre_psth) + threshold scale * std(smooth_pre_psth)
            % Check to make sure there are enough consecutive bins above threshold in post time psth
            is_consecutive = consecutive_check( smooth_post_psth, threshold, # consecutive bins)
            if is_consecutive
                is_sig = significance check (0 = no stats check, 1 = paired t test, 2 = ks test) on pre and post psth
            if is_sig
                calculate receptive field measures
```

