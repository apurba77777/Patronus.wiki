The muggle-friendly spells described below may be used for self-calibration and imaging. Required parameters and input files are mentioned for each spell.


### avgtarget   

Channel average target visibilities using `TarChanAvg`.

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName].ms` or `VisList` in `[WorkDir]/[UvMsDir]` \
Output: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName]_avg.ms` or `VisList_avg` (tricky) in `[WorkDir]/[UvMsDir]`


### imgtarget   

Image the calibrated target using parameters under `Continuum imaging for selfcal`

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName]_avg.ms` or `VisList_avg` (tricky) in `[WorkDir]/[UvMsDir]` \
Output: Image files

### selfcal

Self calibrate visibilities using parameters under `Calibration`

Required file: `[WorkDir]/[UvMsDir]/[ReducedName]_[TargetName]_avg.ms` or `VisList_avg` (tricky) in `[WorkDir]/[UvMsDir]`


Note that it is not required to do these steps in order. Each spell should work as long as the relevant parameters are defined in the parameter file and the required input files exist (in the expected path and under the expected filenames).

Flagging of RFI-affected data can be done on any file, e.g. using CASA, and the flagged file can be used for further processing.

