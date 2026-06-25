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

This file is absolutely necessary to conjure Partonus and contains parameters for data reduction. While all parameters are not required for casting all spells, if necessary parameters are missing spells won't work. A brief description of the parameters is given below.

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

#   Computing and transformation

FlgThreads:   8                       #   Number of threads for flagging
TarChanAvg:   5                       #   Channel averaging factor for selfcal
FinChanAvg:   5                       #   Channel averaging factor for uvsub
TarUvLim:     "3~200klambda"          #   UV range for the target field


# Imaging and self-calibration

VisList:      null                    #   null --> default generated from ReducedName
#    - "30june2024_b4_J1832"          #   List of visibilities (without .ms) for imaging  

PreModel:     ""                      #   Existing model to use

# Continuum imaging for selfcal 

ImgUvLim:     "3~200klambda"          #   UV range to use for imaging
ImUvTaper:    ["35klambda"]           #   UV taper 

ImgSize:      [3000]                  #   In pixel units [rectangle not yet supported]
CellSize:     ["1.0arcsec"]           #   Pixel size
WprojPln:     100                     #   Number of w-projection planes, -1 for automatic
WtRobust:     0.0                     #   Robust for Briggs weighting 

ImNiter:      3000                    #   Number of iterations
ClnSigma:     10.0                    #   N-sigma threshold for cleaning
DeconScls:    [0, 3, 15]              #   Scales for deconvolution
SclBias:      0.5                     #   Bias towards smaller scales

MaskFile:     ""
                                      #   Pre-existing clean mask
scapp:        "p"                     #   Self-cal approach (p, ap, otherwise normal)

#   Self-cal convergence

PeakThresh:   6.0                     #   Peak threshold for source detecion
IslThresh:    5.0                     #   Island threshold       
CenFrac:      0.05                    #   Fractional box size for source detection    
MaxIter:      5                       #   Maximum iterations for full selfcal
MaxSrcs:      6                       #   Maximum number of sources to compare

TolPos:       1.0                     #   Position tolerance in units of uncertainty
TolPeak:      0.1                     #   Fractional tolerance in peak value
TolRms:       0.2                     #   Fractional tolerance in residual RMS



# Final continuum image

FinImage:     "J1832_30june2024_b4"   #   Name of the final image
FinUvLim:     "3~200klambda"          #   UV range to use for imaging
ImRobust:     0.0                     #   Robust for Briggs weighting 
FiNiter:      5000                    #   Number of iterations
FinSigma:     5.0                     #   N-sigma threshold for cleaning



# Snapshot imaging

CubeDir:      "tcubes/"               #   Directory for cubes (within OutDir)

VisUvSub:     null
#    - "30june2024_b4_J1832"           #   List of visibilities (without .ms) for uvsub imaging

TimgSize:     [32]                    #   In pixel units 
TcellSize:    ["1.0arcsec"]           #   Pixel size
TwprojPln:    1                       #   Number of w-projection planes, -1 for automatic
TwtRobust:    0.5                     #   Robust for Briggs weighting 
TavgChan:     2                       #   Channel averaging for snapshot imaging

TphaseCen:    "J2000 258.20191deg -9.18758deg"   #   Phase centre (blank string --> default)