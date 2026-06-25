The muggle-friendly spells described below may be used for self-calibration and imaging. Required parameters and input files are mentioned for each spell.


### avgtarget   

Channel average target visibilities using `TarChanAvg`.


### imgtarget   

Image the calibrated target using


### selfcal

Self calibrate visibilities using 


Note that it is not required to do these steps in order. Each spell should work as long as the relevant parameters are defined in the parameter file and the required input files exist (in the expected path and under the expected filenames).

Flagging of RFI-affected data can be done on any file, e.g. using CASA, and the flagged file can be used for further processing.

