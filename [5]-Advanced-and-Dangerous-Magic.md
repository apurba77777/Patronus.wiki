Patronus supports simple charms as well as advanced magic. However, use of advanced and dangerous magic is NOT recommended unless you are completely certain about what you are doing. 

WARNING: Use of dangerous spells could lead to absolute disaster...  


##   Simple & convenient charms          

### obliviate   

_Clear/overwrite existing files if necessary_. This is passed as an option to the bash script, NOT as a regular spell (i.e. as `--obliviate` and NOT `-s obliviate`).

### lumos       

_List Usable Modes On Screen_. Prints supported spells and charms on the terminal.

### revelio     

_Reveal configuration parameters_. Prints parameters read from `parfile` on the terminal. 


***

##   Advanced spells and charms 

Should NOT be attempted before passing O. W. L.s

                        
### accio       

_Accumulate Continuum Components in Image Output_. Finds sources in the input image and generates a source catalogue.

Required image file: `[WorkDir]/[ImgDir]/[TargetName]_[imnew].image.tt0` where `imnew` is the string passed in `-i`.

### scourgify   

_Scrutinize Calibration Outputs and Ultimate Robustness of Gains with Image Files Yielded_. Checks if self-calibration has converged using `self-cal convergence` parameters.

Required image **files**: `[WorkDir]/[ImgDir]/[TargetName]_[imnew].image.tt0` where `imnew` is the string passed in `-i` and `[WorkDir]/[ImgDir]/[TargetName]_[imold].image.tt0` where `imold` is the string passed in `-j`

### incendio    

_Image Normal Continuum Emission using Nice Data from Interferometric Observations_. Makes the _final_ continuum image using `Continuum imaging for selfcal` parameters and `Final continuum image` parameters where the latter are chosen over the former if necessary. 

Required the same input files as normal imaging.


***
  
##   Dangerous spells and curses 

Extreme caution recommended !! Should NOT be attempted before passing N.E.W.T.s

### crucio      

_Calibrate Response for an Uncorrupted Channel Isolated from Observation_. Calibrates the single channel file starting from the raw UVFITS using `CalIter` iterations of flagging and gain calibration.

### defodio     

_Determine Effects of Frequency Ousting Detected Interference in Observation_. Calibrates bandpass using outputs of single channel gain calibration, and `BpIter` iterations of flagging and bandpass calibration. Returns calibrated and flagged target visibilities.

### confringo   

_Calibrate Observation for Normal and Frequency Response of the Instrument with Natural Good Objects_. Returns gain and bandpass calibrated and flagged target visibilities.

### imperio     

_Iterative Mapping of Persistent Emission in Radio using Interferometric Observations_. 

### reducto     

_Reduce entire dataset to usable calibrated target outputs_.

### rictusempra 

_Remove Image Components Through Uv Subtraction and Endeavour Mitigation of Persistent Radio Aberrations_.

### petrificus  

_Produce and Encapsulate Time Resolved Images into a Fits Image by Combining Unique Snapshots_.
