Patronus reads relevant input parameters from parameter files. While some are expected in plain text format, some others are required to be provided in YAML ([https://yaml.org/about/](url)) syntax.


## List of Known RFI-affected Frequency Ranges (`rfifile`) 

This file should provide a list of frequency ranges (in MHz) to be flagged at the beginning. It should always contain at least two lines where the first line should always have a dummy frequency range `0.0 0.0` (space separated). From second line onward, each line represent an RFI-affected frequency range which will be flagged. A valid file would have contents like the following.     

`0.0         0.0`\
`150.0       153.0`\
`171.0       179.0`

This file is _not necessary to conjure Patronus_. Missing `rfifile` or passing a blank path simply leads to the assumption that there are no known RFI-affected frequency Ranges.  

## Flagging Parameters for aNKflag (`ankpar`)

This file should be written in YAML syntax and is necessary only if you intend to use aNKflag to identify and flag RFI in the visibility data. It is recommended to use the sample file as a reference and edit its contents as necessary. 

Description of some of the parameters in this file are given below. 

* `UgridCal` & `VgridCal`:   Gridsize in U & V for calibrators
* `UgridTar` & `VgridTar`:   Gridsize in U & V for Target
* `Npols`:    Number of polarizations (usually 1, 2 or 4)
* `N_ants`:   Maximum number of antennas
* `FlagMode`:   Flaging mode ('baseline' / 'uvbin') 
* `ScanFlMean`:   Parameters for flagging entire scans  [FLAGON, tolerance_mean, tolearnce_rms, min fraction (should be > 0.01)]]                                               (ONLY for 'baseline' mode)
* `ScanBrkSec`: Minimum scan break time in seconds (ONLY for 'baseline' mode)

The rest of the parameters are discussed in context of the relevant spells. Leave other parameters with their default values given in the sample file.


If this file is missing, flagging with aNKflag will not work but everything else should.


## Calibration and Imaging Parameters (`parfile`)

This file is absolutely necessary to conjure Partonus and contains parameters for data reduction. While all parameters are not required for casting all spells, if necessary parameters are missing spells won't work. Some parameters are _only relevant for advanced magic_ and can be ignored for normal usage. A brief description of the parameters is given below.

### Paths and Directories 

* `RawDir`: Directory containing the raw FITS files 
* `WorkDir`: Directory to store all intermediate data products 
* `OutDir`: Directory to store _final_ data products
* `UvMsDir`: Sub-directory for intermediate UV files (Within `WorkDir`)
* `LogDir`: Sub-directory for logs and diagnostics (Within `WorkDir`)
* `ImgUvDir`: Sub-directory for UV files for imaging (Within `WorkDir`)
* `ImgDir`: Sub-directory for images (Within `WorkDir`)

### Data files and field identifiers

* `RawUvFile`: Name of the FITS file without `.fits` (in `RawDir`)
* `RawFlagFiles`: Full paths to GMRT flag files (leave blank if not available)
* `ReducedName`: A shorter identifier of the data. Easier to identify if the same string as in `WorkDir` is used.
* `TargetName`: Name of the target field (as in the FITS file)

### Visibility selection 

* `CorrProds`: Correlation products to use
* `FreqRange`: Frequency range in MHz to use for analysis. Channels outside this range will be ignored.

###  Calibration 

* `SingleChan`: Frequency in MHz of the single channel file 
* `FluxCal`: Flux calibrator
* `PhaseCal`: Phase calibrator
* `CalUvLim`: UV range for calibration
* `GainInt`: Gain solution interval
* `RefAntenna`: Reference antenna
* `MinSNR`: Minimum SNR
* `OutThresh`: Outlier thresholds in units of RMS
* `CalScanEnd`: Seconds to flag at either end of the calibrator scans
* `CalIter`: Flag-cal iterations (Only relevant for advanced magic) 
* `BpIter`: Flag-bandpass iterations (Only relevant for advanced magic) 

###   Computing and transformation

* `FlgThreads`: Number of threads for flagging
* `TarChanAvg`: Channel averaging factor for selfcal
* `FinChanAvg`: Channel averaging factor for uvsub
* `TarUvLim`: UV range for the target field

### Imaging and self-calibration

* `VisList`: List of visibilities (without .ms) for imaging. `null` implies default generated from `ReducedName`. Otherwise, provide a list in YAML syntax.  
* `PreModel`: Existing model to use

### Continuum imaging for selfcal 

* `ImgUvLim`: UV range to use for imaging
* `ImUvTaper`: UV taper 
* `ImgSize`: Image size in pixel units [rectangle not yet supported]
* `CellSize`: Pixel size
* `WprojPln`: Number of w-projection planes, -1 for automatic
* `WtRobust`: Robust for Briggs weighting 
* `ImNiter`: Number of iterations
* `ClnSigma`: N-sigma threshold for cleaning
* `DeconScls`: Scales for deconvolution
* `SclBias`: Bias towards smaller scales
* `MaskFile`: Pre-existing clean mask
* `scapp`: Self-cal approach. p, ap, otherwise normal. (Only relevant for advanced magic)

###   Self-cal convergence

* `PeakThresh`: Peak threshold for source detection (Only relevant for advanced magic)
* `IslThresh`: Island threshold (Only relevant for advanced magic)       
* `CenFrac`: Fractional box size for source detection (Only relevant for advanced magic)   
* `MaxIter`: Maximum iterations for full selfcal (Only relevant for advanced magic)
* `MaxSrcs`: Maximum number of sources to compare (Only relevant for advanced magic)
* `TolPos`: Position tolerance in units of uncertainty (Only relevant for advanced magic)
* `TolPeak`: Fractional tolerance in peak value (Only relevant for advanced magic)
* `TolRms`: Fractional tolerance in residual RMS (Only relevant for advanced magic)

### Final continuum image

* `FinImage`: Name of the final image
* `FinUvLim`: UV range to use for imaging
* `ImRobust`: Robust for Briggs weighting 
* `FiNiter`: Number of iterations
* `FinSigma`: N-sigma threshold for cleaning

### Snapshot imaging

* `CubeDir`: Directory for cubes (within `OutDir`)
* `VisUvSub`: List of visibilities (without .ms) for uvsub imaging. `null` implies default generated from `ReducedName`. Otherwise, provide a list in YAML syntax.
* `TimgSize`: Image size in pixel units 
* `TcellSize`: Pixel size
* `TwprojPln`: Number of w-projection planes, -1 for automatic
* `TwtRobust`: Robust for Briggs weighting 
* `TavgChan`: Channel averaging for snapshot imaging
* `TphaseCen`: Phase centre (blank string implies default value)

See descriptions of spells for further details about their respective relevant parameters.