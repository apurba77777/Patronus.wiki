Basic calibration of GMRT data may be done using the muggle-friendly spells described below. Required parameters and input files are mentioned for each spell.

### fitstoms    

Convert FITS file to MS format. 

Required file: `[RawDir]/[RawUvFile].fits` (optionally `RawFlagFiles`)\
Output: `[WorkDir]/[UvMsDir]/[ReducedName].ms`

### initrawms   

Initialize raw MS file for processing by selecting data using `CorrProds`, `FreqRange` and `CalScanEnd`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName].ms` (optionally `rfifile`)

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


### exbpcal     

Extract bandpass calibrator file using `CorrProds`, `CalUvLim` and `FLuxCal`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName].ms`, `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.fl` \
Output: `[WorkDir]/[UvMsDir]/[ReducedName]_bpcal_[FluxCal].ms`


### calbpcal    

Calibrate bandpass using `FLuxCal`, `CalUvLim`, `RefAntenna` and `MinSNR`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_bpcal_[FluxCal].ms` \
Output: `[WorkDir]/[UvMsDir]/[ReducedName]_bpcal_[FluxCal].bp` 

### extarget   

Extract calibrated target file using `TargetName`, `TarUvLim` and `CorrProds`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName].ms`, `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.fl` and `[WorkDir]/[UvMsDir]/[ReducedName]_bpcal_[FluxCal].bp` \
Output: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName].ms`

Note that it is not required to do these steps in order. Each spell should work as long as the relevant parameters are defined in the parameter file and the required input files exist (in the expected path and under the expected filenames).

Flagging of RFI-affected data can be done on any file, e.g. using CASA, and the flagged file can be used for further processing.

