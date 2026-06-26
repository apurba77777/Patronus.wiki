Patronus includes aNKflag, a not-so-user-friendly software to identify and flag RFI-affected data in GMRT observations. A standalone version of aNKflag is available at [https://github.com/devojyoti96/ankflag](url), which is essentially the same as the version included here.

Parallel processing is enabled in aNKflag and the number of CPU threads is set by the parameter `FlgThreads`. 

## Spells for Flagging RFI-affected Data using aNKflag

### flagch0     

Flag (only) calibrators in the single channel file. Flagging parameters are set by `FlgCalCh0` in the `ankpar` file.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_ch0.ms`

Flagging is done on the input file itself. Keep a back-up for safety.  


### flagbpcal   

Flag the bandpass calibrator file. Flagging parameters are set by `FlgCalBp` in the `ankpar` file.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_bpcal_[FLuxCal].ms`

Flagging is done on the input file itself. Keep a back-up for safety. 


### flagtarget  

Flag calibrated target file. Flagging parameters are set by `FlgNorm` in the `ankpar` file.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName].ms`

Flagging is done on the input file itself. Keep a back-up for safety. 

### flagselfcal 

Flag self-calibrated visibilities. Flagging parameters are set by `FlgNorm` in the `ankpar` file.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName]_avg.ms` or `VisList_avg` (tricky) in `[WorkDir]/[UvMsDir]`

