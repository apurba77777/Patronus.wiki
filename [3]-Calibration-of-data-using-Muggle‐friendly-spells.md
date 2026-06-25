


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

Calibrate the single channel file using `FLuxCal`, `PhaseCal`, `CalUvLim`, `GainInt`, `RefAntenna`, `MinSNR`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.ms` \
Output: `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.cal`, `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.fl` 


### exbpcal     

//  Extract bandpass calibrator file

### calbpcal    

//  Calibrate bandpass


### extarget   

 //  Extract calibrated target file

### flagch0     

//  Flag single channel file


### flagbpcal   

//  Flag bandpass calibrator file

### flagtarget  

//  Flag calibrated target file