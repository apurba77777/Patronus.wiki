Basic calibration of GMRT data and imaging may be done using the muggle-friendly spells described below. These are simple wrappers around the relevant CASA tasks, which provides a convenient way to keep track of processing. 

Required parameters and input files are mentioned for each spell.


# Basic Calibration

## Spells to initialize processing of raw GMRT data 
### fitstoms    

Convert FITS file to MS format. 

Required file: `[RawDir]/[RawUvFile].fits` (optionally `RawFlagFiles`)\
Output: `[WorkDir]/[UvMsDir]/[ReducedName].ms`


### initrawms   

Initialize raw MS file for processing by selecting data using `CorrProds`, `FreqRange` and `CalScanEnd`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName].ms` (optionally `rfifile`)



## Spells for (time-dependent) gain calibration using a single channel 
### makech0     

Create single channel file using `SingleChan`

Required file: `[WorkDir]/[UvMsDir]/[ReducedName].ms` \
Output: `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.ms`


### fluxch0     

Set flux density of the single channel file using `FluxCal`

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.ms`


### calch0      

Calibrate the single channel file using `FLuxCal`, `PhaseCal`, `CalUvLim`, `GainInt`, `RefAntenna` and `MinSNR`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.ms` \
Output: `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.cal`, `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.fl` 



## Spells for bandpass calibration 
### exbpcal     

Extract bandpass calibrator file using `CorrProds`, `CalUvLim` and `FLuxCal`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName].ms`, `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.fl` \
Output: `[WorkDir]/[UvMsDir]/[ReducedName]_bpcal_[FluxCal].ms`


### calbpcal    

Calibrate bandpass using `FLuxCal`, `CalUvLim`, `RefAntenna` and `MinSNR`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_bpcal_[FluxCal].ms` \
Output: `[WorkDir]/[UvMsDir]/[ReducedName]_bpcal_[FluxCal].bp` 


## Spells to extract calibrated target visibilities
### extarget   

Extract calibrated target file using `TargetName`, `TarUvLim` and `CorrProds`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName].ms`, `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.fl` and `[WorkDir]/[UvMsDir]/[ReducedName]_bpcal_[FluxCal].bp` \
Output: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName].ms`

Note that it is not required to do these steps in order. Each spell should work as long as the relevant parameters are defined in the parameter file and the required input files exist (in the expected path and under the expected filenames).

Flagging of RFI-affected data can be done on any file, e.g. using CASA, and the flagged file can be used for further processing.


***

# Imaging and Self-calibration

## Spells to prepare target visibilities for imaging

### avgtarget   

Channel average target visibilities using `TarChanAvg`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName].ms` or `VisList` in `[WorkDir]/[UvMsDir]` \
Output: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName]_avg.ms` or `VisList_avg` (tricky) in `[WorkDir]/[UvMsDir]`


## Spells to make an image from visibilities

### imgtarget   

Image the calibrated target using parameters under `Continuum imaging for selfcal`. The images will be created in `ImgDir` with the string identifier passed in the command line argument `-i/--imnew`. Use the option `--save` to save the continuum model in the model column. Use the `--interactive` option if you intend to add/modify the clean-mask interactively.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName]_avg.ms` or `VisList_avg` (tricky) in `[WorkDir]/[UvMsDir]` \
Output: Image files

## Spells to self-calibrate visibilities using the continuum model

### selfcal

Self calibrate visibilities using parameters under `Calibration`. Use the `-p/--pcal` option if you want to run a phase-only self-calibration. Otherwise self-calibration will be done for both amplitude and phase.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName]_avg.ms` or `VisList_avg` (tricky) in `[WorkDir]/[UvMsDir]`


Once again, note that it is not required to do these steps in order. Each spell should work as long as the relevant parameters are defined in the parameter file and the required input files exist (in the expected path and under the expected filenames).

Flagging of RFI-affected data can be done on any file, e.g. using CASA, and the flagged file can be used for further processing.

