## Peakpicking

Peakpicking in SLAW is done using three different algorithms, one is the rest of the data workflow is done using the ADAP peakpicking algorithm [(DOI)](https://pubs.acs.org/doi/abs/10.1021/acs.analchem.7b00947) implemented in the MZmine2 software [(DOI)](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-11-395), the FeatureFinderMetabo algorithm implemented in openMS [(DOI)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3879626/) and CentWave as implemented in XCMS [(DOI)](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-9-504). You can change the selected peakpicking by setting the __peakpicking/algorithm__ to _ADAP_, _openMS_ or _CENTWAVE_

Both peak picking includes two main steps, the construction of mass traces which detect peaks with a close mass in consecutive scans (traces_constructions section in _parameters.txt_) and chromatograms deconvolutions which detect chromatographic peaks along the mass traces (peaks_deconvolution section in _parameters.txt_). A lot of parameters are conceptually similar between the three algorithms.

As peakpicking algorithm typically includes a lot of parameters, SLAW includes parameter optimization. More details is given [here](https://github.com/zamboni-lab/SLAW/wiki/Parameters_optimization)

### Parameters:

#### Common:

* __noise_level_ms1:__ (_Integer_). An absolute noise threshold (Count or intensity) to be used on MS1. Any points in a RAW file below this file will be discarded. This should not be too high, as low intensity part can still occurs at the border of a peak. Typically 150 for TOF and 15000 for Orbitrap.

*  __noise_level_ms2:__ (_Integer_). An absolute noise threshold to be used on MS2. Any points in a RAW file below this file will be discarded. This should not be too high, as low intensity fragment can still be informative.

- __trace_construction/ppm__: (_Float_). The maximum deviation between peaks in consecutives scans in to build a mass trace.
- __trace_construction/min_scan__: (_Integer_). The minimum number of points in a mass trace.
- __peaks_deconvolution/SN__: (_Float_). The Signal-to-Noise threshold used. This quantity should be optimized generally as their values is very different depending from the algorithms.
- __peaks_deconvolution/peak_width__: (_Float_,_Float_). The peakwidth of the chromatographic peaks __in minutes__. This is also used in the FeatureFinderMetabo algorithm to determine wavelet ranges.
- __peaks_deconvolution/noise_level__: (_Float_). The minimum feature height for a feature to be kept. It is different from __noise_level_ms1__ as it is a threshold applied to the detected peaks after the peakpicking is finished.
- __peaks_deconvolution/ms2_mz_tol__: (_Float_). The tolerance in Dalton to map a an MS2 precursor to a peak.
- __peaks_deconvolution/ms2_rt_tol__: (_Float_). The tolerance in minutes to map an MS2 precursor to a peak.
- __peaktable_filter__: (_String_). A string describing the postprocessing to apply to the peaktable. The default is to only take the 30000 most intense peaks. This is especially useful to handle large-scale acquisition on complex matrix which can reach the hundred of thousands of features on long gradients. You can find more informations here: (INCOMING)


#### FeatureFinderMetabo only:

* __trace_construction/num_outliers__:  (_Integer_). The maximum number of outliers allowed in a mass trace.

#### ADAP only:

* __peaks_deconvolution/rt_wavelet__:  (_Float_,_Float_). The wavelet range used by the ADAP algorithm.
* __peaks_deconvolution/coefficient_area_threshold__:  (_Float_). The coefficient area threshold used to filter the peaks.

### XCMS only:

* None
