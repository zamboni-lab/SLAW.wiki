Ion annotation in SLAW is performed using an expanded version of the cliqueMS methodology [(DOI)](https://doi.org/10.1093/bioinformatics/btz207). It works by calculating the cosine similarity between EICs (Extracted ions chromatograms), building a similarity graph, and detecting complete components. To reduce computational overhead, the EICs are only extracted from a selected number of QCs files, given by __ion_annotation/num_files__. The components are then annotated using the InterpretMSspectrum package [(DOI)](https://pubs.acs.org/doi/10.1021/acs.analchem.6b02743), which use a list of adducts also provided in the _parameters.txt_. The polarity of the datasets is given in the __ion_annotation/polarity__ and the adducts are given in __ion_annotation/adducts_negative__, __ion_annotation/main_adducts_negative__ and __ion_annotation/adducts_positive__, __ion_annotation/main_adducts_positive__ depending of the polarity. FOr a clique to be annotated, the most intense adducts need to be one of the __main_adducts__ adducts. The other ions will be annotated using __adducts__. It is possible to add more adducts by adding more rows into the adducts list. It is also used to detected the isotopes, as most __ion_annotation/max_isotopes__ with at most a charge of __ion_annotation/max_charge__.

parameters :
* __polarity:__ (_String_) The polarity of the acquisition 'positive' or 'negative'
* __adducts_negative:__ (_Strings_) A list of adducts, which can be used, also including fragment. It should be 'NONE' if the data is in negative mode only. These adducts as well as all the others can be specified manually, as _[M+H]+_ or _[M+2H]2+_ for examples.
* __main_adducts_negative__ (_Strings_) A list of the main adducts, which are the authorized annotation of the most intense peaks. It should be 'NONE' if the data is in negative mode only.
* __adducts_positive:__ (_Strings_) See __adducts_negative__.
* __main_adducts_positive:__ (_Strings_) See __main_adducts_negative__.
* __dmz:__ (_Float_) Minimum mass tolerance used to annotate adducts and isotopes.
* __max_charge:__ (_Integer_) The maximum number of charges allowed, used in both raw isotopic patterns extraction data and to dereplicate features.
* __max_isotopes:__ (_Integer_) The maximum number of isotopic peaks detected, used in both raw isotopic patterns extraction data and to dereplicate features.
* __min_filter:__ (_Integer_) The minimum number of detections of features for it to be annotated. This can speed up computations if needed.
* __num_files:__ (_Integer_) The number of files used to generate EICs profile for ion annotations. This number should be at most 100 to avoid computational overhead.
* __ppm:__ (_Float_) A ppm mass tolerance is used to annotate adducts and isotopes.


