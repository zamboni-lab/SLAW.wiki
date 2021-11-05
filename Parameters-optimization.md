Parameters optimization in SLAW can be performed using the three peak picking methods is performed using a response surface optimization method similar to IPO. It uses a derivative-free optimization method. To allow parameters optimization the __optimization/need_optimization__ parameters need to be switched from _false_ to _true_. All processing files creating by this step are placed in the output folder in a temp_optim subprocess. The final parameters set will be overwritten in the _parameters.txt_ file, the initial parameters.txt will be written initial_parameters.txt

The parameters of the __grouping__ or __peak picking__ step will be optimized if they include a range file in the optimization file.

Optimization is then performed on a subset of files taken from the QC files if the information is provided or any other files otherwise. Moreover, to speed up the optimization process, only a subset of the mass ranges is considered. This subset is composed of 100 mass bins of size 1, selected to ensure that intense peaks and their isotopes are extracted. The number of files used can be tuned using the __optimization/files_used__ arguments.  These files can also be filtered to remove any point below a threshold using the __optimization/noise_threshold__ argument.

At most __optimization/num_iterations__ sampling steps are performed, each including  __optimization/number_of_points__  points  (This number will always be at least _20_ and at most _60_ ) are sampled to be equally spaced in the current parameter bounds. Peak picking is performed and a metric is evaluated on each sampled experiment. These sampled points are then used to estimates a polynomial surface using a LASSO regression. The maximum of the surface is then estimated using the 'L-BFGS-B' algorithm as implemented in python. The variables corresponding to non-zero coefficients are extracted (At most 3) and the range of these parameters is reduced, the estimated maximum position on the polynomial surface is also added to the next iteration. 

Some parameters notably related to alignment are tough to optimize as they depend on all the samples, or they depend on the preprocessing of the data and are very hard to estimate correctly, these notably include the raw data noise (__noise_level_ms1__ and __noise_level_ms2__) and features levels noise (__peaks_deconvolution/noise_level__). Therefore, these parameters should be tuned manually before any optimization.

SLAW optimization metric for both alignment and peak picking is the harmonic mean of 2 metrics, one representing sensitivity and the other representing robustness, more detail s available in the original publication.

The optimization process used by SLAW has the following parameters:

* __optimization/need_optimization__: (_Boolean_) Shall the parameters be optimized at all. If it is set to true, only the parameters which have a _range_ will be optimized.
* __optimization/noise_threshold__: (_Float_) A noise threshold top filter the mzML files.
* __optimization/files_used__: (_Integer_) The number of QC files that will be used during optimization. 
* __optimization/num_iterations__: _(Integer)_ The maximum number of sampling steps. If there is no improvement after a sampling step the optimization stops. Typically 10 iterations should be enough.
* __optimization/number_of_points__: _(Integer)_ The number of points sampled at each step. It should be superior to 20. If it is not it will be set to 20. A higher number of points will give you better results. 

The results of the optimization are stored in the _temp_optim_ subfolder of the output directory. Two important files are notably __summary_par_peakpicking.csv__ and __summary_par_alignment.csv__ which store the values of the parameters as well as the optimization stored as the parameters. The mzML of the raw files after filtrations and mass range selection can be found in __output/temp_optim/mzML__
