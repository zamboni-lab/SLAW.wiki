SLAW allows filtration of the features based on two criteria, the ratio of intensity compared to blank and the fraction of detection in QC files. These two metrics are calculated after the alignment has been performed. Therefore it only has two arguments :
* __filtering/fold_blank__: (_Float_) A threshold based on the intensity of the features, which is the intensity of the features in samples of the intensity of the features in the blanks.
* __filtering/fraq_qc__: (_Float_) A threshold based on the fraction of detection of peaks for each feature in QC.

To apply a different filtering threshold, delete the datamatrix created in _output/datamatrix_, change the threshold and relaunch SLAW on the same folder, it will rebuild the datamatrix and recreate it with the new filtration.