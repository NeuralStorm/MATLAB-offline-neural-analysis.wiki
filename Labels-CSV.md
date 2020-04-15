# Labels
## Naming Convention
ABC###_labels.csv where ABC = project id and ### = animal id

## Summary
In order to organize the data into structs and to analyze groupings of variables correctly, a labels csv is needed. Electrodes may be planted in different locations or layers in the brain and labels provides a way to organize the groups of electrodes into similar groups. A labels file needs to be present in every animal directory. The labeling function expects there to be 7 columns: sig_channels, channel, label, label_id, recording_session, date, and notes. Please see below for an example.

The sig_channel column is a list of signal channels found from the parser. Since the label function works by taking the intersection between the channel map found in the parser and the labels csv for that recording session, it is crucial that you verify that the channel map matches the names in the labels csv. The channel column is an additional mapping provided to help keep disjointed signal channel sets organized. The next column contains the label associated with each signal channel. The third column is the value assigned to that label. For example, Sig001a might have been implanted in the left hemisphere and is labeled as 'left' with a value of 1. Meanwhile, Sig0016a might be in the right hemisphere so it is labeled as 'right' with a value of 2. The next two columns are optional and are meant for general bookkeeping. The date corresponds to the date of the recording and follows the YYYYMMDD format. The notes column can be used to give extra details about that channel, such as SNR, confidence level of knowing the electrode is in that location, or anything else you want. The notes will be carried through the analysis and will be appended to the output csvs so that they are not lost.

# Algorithm
The labels are applied to the signal channels by taking an intersection between the channels in the csv and the channel map in the recording session, the current recording session with the recording session in the labels, and the labels given in the labels csv:  
```m
label_data = intersection(channel map with desired channels in csv, label, recording session)
```

## Example labels.csv:

| sig_channels  |selected_channels|user_channels| label         | label_id|recording_session|date     |recording_notes|
| :-----------: |:----------------:|:-----:|:-------------:| :------:|:---------------:|:-------:|:-------------:|
| sig001a       |1|sig001 | Right         | 1       |1                |YYYYMMDD |Blah           |
|     &#8942;   |&#8942;|&#8942;|    &#8942;    |  &#8942;|&#8942;          |&#8942;  |&#8942;        |
| sig064d       |0|sig064 | Left          |     2   |1                |YYYYMMDD |Blah           |
| sig001a       |1|sig001 | Right         | 1       |2                |YYYYMMDD |Blah           |
|    &#8942;    |&#8942;|&#8942;|    &#8942;    |  &#8942;|&#8942;          |&#8942;  |&#8942;        |
| sig064d       |1|sigg064| Left          |     2   |2                |YYYYMMDD |Blah           |