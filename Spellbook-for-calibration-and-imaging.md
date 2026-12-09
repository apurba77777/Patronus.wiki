## Reading this grimoire

<br>  

Each spell is cast through the wand, `conjure.sh -c <config> -s <spell> [flourishes]`, one spell per casting, and is set out with its ingredients, reagents and yield.

<br>  

| Term | Meaning |
| --- | --- |
| **Flourishes** | Command-line options that change how a spell is cast (`-i`, `-j`, `-p`, `--save`, `--interactive`, `--obliviate`) |
| **Ingredients** | Keys read from the main parameter file |
| **Reagents** | Files that must already exist before casting |
| **Yield** | Files and data the spell leaves behind |

<br>  

**Where things are kept** (path shorthand used throughout):

| Symbol | Meaning |
| --- | --- |
| `U` | `WorkDir + UvMsDir`: the vault of calibration MSs and tables |
| `I` | `WorkDir + ImgUvDir`: averaged, self-calibrated and uv-subtracted MSs |
| `M` | `WorkDir + ImgDir`: CASA images |
| `L` | `WorkDir + LogDir`: aNKflag logs and diagnostic plots |
| `O` | `OutDir`: the finished products; `O/C` = `OutDir + CubeDir` |
| `R` | `ReducedName` |
| `T` | `TargetName` |
| `F`, `P` | `FluxCal`, `PhaseCal` |
| `vis` | each entry of `VisList` (default `R_T`) |
| `uvis` | each entry of `VisUvSub` (default `R_T`) |
| `cwd` | the chamber you cast from (the directory you run `conjure.sh` in) |

<br>  

**Laws that bind every spell**

- Ingredients: `WorkDir`, `UvMsDir`, `LogDir`, `ImgUvDir`, `ImgDir`, `OutDir`, `CubeDir`, `VisList` and `VisUvSub` are read at every casting, and any missing directory is conjured into being.
- Reagents: the configuration scroll `<config>.con` and the parameter file it names (`parfile`, without `.yml`).

<br>  

**Laws that bind every warding spell** (marked *aNKflag* below; these drive off RFI)

- Reagents: the aNKflag parameter file (`flgpar`, without `.yml`) and `Pipe_Dir/ankflag_3/` (`runank.py`, the `ankflag` binary, `glogout.dat`). Without the `flgpar` file the ward silently fails to take hold and nothing is flagged.
- Ingredients: `FlgThreads`, plus the rule list named for each spell.
- Leaves in `cwd`: `glogout.dat` (copied once) and `ankscratch/` (swept away at the end).
- Yield: an aNKflag log, `L/<prefix>_<name>_log.txt`, for each casting.

## Simple and convenient charms

Charms work no change on the data. Like every spell they read the parameter file and conjure any missing directories.

| Charm | Effect |
| --- | --- |
| `obliviate` | Not cast on its own: as the `--obliviate` flourish it lets spells wipe and remake earlier products |
| `lumos` | _List Usable Modes On Screen_ -- Lights up the list of spells on screen |
| `revelio` | Reveals the parameter file as the wand reads it (a quick test of the YAML) |

## Muggle-friendly spells

Each muggle-friendly spell does one step, and they are set out here in the order the wand lists them. The calibration spells (`fitstoms` to `flagtarget`) turn the raw GMRT FITS file into a calibrated, flagged target, `U/R_T.ms`. The imaging and self-calibration spells (`avgtarget` to `flagselfcal`) act once on every `vis` in `VisList`; the continuum-subtraction and snapshot spells (`getuvsub` to `makefits`) once on every `uvis` in `VisUvSub`. To chain them into one casting, see the dangerous spells and curses.

### `fitstoms` — the Transfiguration Charm

Turns the raw GMRT FITS file into a Measurement Set, inscribes a `listobs` summary beside it, and draws the two fields with the smallest data volume as they first appear: amplitude and phase against frequency, across the whole band, one row per field. The charm refuses to act, and draws nothing, if `U/R.ms` already exists, unless the `--obliviate` flourish wipes it first.

- **Ingredients:** `RawDir`, `RawUvFile`, `RawFlagFiles`, `ReducedName`
- **Reagents:** `RawDir/RawUvFile.fits`; any GMRT flag files named in `RawFlagFiles`
- **Yield:** `U/R.ms`, `U/R.ms.listobs`; `L/rawspec_R.png`, raw `DATA` for the two fields with the smallest data volume (number of visibilities; empty fields skipped), one row per field (log₁₀ amplitude on the left, phase on the right, against frequency in GHz), before any flagging or trimming

If the file holds fewer than two fields with data, the charm cries out a clear warning that the file is strange, plots what it can, and carries on.

### `initrawms` — the First Cleansing

Banishes autocorrelations, the first and last `CalScanEnd` seconds of every scan, and every frequency range listed in the RFI file. It then keeps only `FreqRange` and `CorrProds`, averaging `IniChanAvg` channels.

- **Ingredients:** `CalScanEnd`, `FreqRange`, `CorrProds`, `IniChanAvg`
- **Reagents:** `U/R.ms`; the RFI file (`rfifile` in the `.con`; its first row is a dummy, and at least two rows are needed)
- **Yield:** `U/R.ms`, overwritten in place (through a temporary `U/R_temp.ms`)

### `makech0` — the Single-Channel Distillation

Distils the channel nearest `SingleChan` for the two calibrators into a small file of their own. It will not overwrite an earlier distillation unless `--obliviate` is given.

- **Ingredients:** `SingleChan`, `FluxCal`, `PhaseCal`, `CorrProds`, `CalUvLim`, `CalTimeAvg`
- **Reagents:** `U/R.ms`
- **Yield:** `U/R_ch0.ms`

### `fluxch0` — the Naming of the Flux Calibrator

Tells the single-channel file how bright its flux calibrator truly is (CASA `setjy`).

- **Ingredients:** `FluxCal`
- **Reagents:** `U/R_ch0.ms`
- **Yield:** the model column of `U/R_ch0.ms`

### `calch0` — the Gain Binding

Binds the antennas' gains through time on both calibrators, lends the flux calibrator's brightness to the phase calibrator (`fluxscale`), and applies the binding.

- **Ingredients:** `FluxCal`, `PhaseCal`, `GainInt`, `RefAntenna`, `MinSNR`, `OutThresh`
- **Reagents:** `U/R_ch0.ms`, already named by `fluxch0`
- **Yield:** `U/R_ch0.cal` (gains), `U/R_ch0.fl` (flux-scaled gains), the corrected column of `U/R_ch0.ms`, `L/cal_R_ch0.png`

### `flagch0` — the Calibrator Ward (*aNKflag*)

Raises a ward around each calibrator: exports it, flags it with the `FlgCalCh0` rules in `uvbin` mode (grid `UgridCal` × `VgridCal`), and carries the flags back.

- **Ingredients:** `FluxCal`, `PhaseCal`, `FlgThreads`
- **Reagents:** `U/R_ch0.ms` with its corrected column (cast `calch0` first)
- **Yield:** flags in `U/R_ch0.ms`; `U/R_ch0_fcal.fits`, `U/R_ch0_fcal_f.fits`, `U/R_ch0_fcal_f.ms` and the same three for `_pcal`; `L/cal_ch0.png`; logs `L/fcal_F_log.txt`, `L/pcal_P_log.txt`

### `exbpcal` — the Summoning of the Bandpass Calibrator

Applies the gain binding to the flux calibrator in the full MS, summons it out into its own file and names its brightness.

- **Ingredients:** `FluxCal`, `CorrProds`, `CalUvLim`, `CalTimeAvg`
- **Reagents:** `U/R.ms`, `U/R_ch0.fl`
- **Yield:** `U/R_bpcal_F.ms` (with model); the corrected column of `U/R.ms` for the flux calibrator

### `calbpcal` — the Bandpass Binding

Binds the shape of the band on the flux calibrator (600 s solution interval, fixed in the code) and applies it.

- **Ingredients:** `FluxCal`, `RefAntenna`, `MinSNR`
- **Reagents:** `U/R_bpcal_F.ms`
- **Yield:** `U/R_bpcal_F.bp`, the corrected column of `U/R_bpcal_F.ms`, `L/bpcal_R_F.png`

### `flagbpcal` — the Bandpass Ward (*aNKflag*)

Wards the bandpass-calibrated flux calibrator with the `FlgCalBp` rules in `baseline` mode.

- **Ingredients:** `FluxCal`, `FlgThreads`
- **Reagents:** `U/R_bpcal_F.ms` with its corrected column
- **Yield:** flags in `U/R_bpcal_F.ms`; `U/R_bpcal_F.fits`, `U/R_bpcal_F_f.fits`, `U/R_bpcal_F_f.ms`; `L/bpcal_F_calibrated.png`; log `L/bpcal_F_log.txt`

### `phcalbpcal` — the Bandpass Binding, by the phase calibrator

The same binding as `calbpcal`, worked on the phase calibrator.

- **Ingredients:** `PhaseCal`, `RefAntenna`, `MinSNR`
- **Reagents:** `U/R_bpcal_P.ms` (from `modpcalspec`)
- **Yield:** `U/R_bpcal_P.bp`, the corrected column of `U/R_bpcal_P.ms`, `L/bpcal_R_P.png`

### `phflagbpcal` — the Bandpass Ward, on the phase calibrator (*aNKflag*)

The same ward as `flagbpcal`, raised around the phase calibrator.

- **Ingredients:** `PhaseCal`, `FlgThreads`
- **Reagents:** `U/R_bpcal_P.ms` with its corrected column
- **Yield:** flags in `U/R_bpcal_P.ms`; `U/R_bpcal_P.fits`, `U/R_bpcal_P_f.fits`, `U/R_bpcal_P_f.ms`; `L/bpcal_P_calibrated.png`; log `L/bpcal_P_log.txt`

### `modpcalspec` — the Divination of the Phase Calibrator's Spectrum

Takes the phase-calibrator scans nearest the flux calibrator, applies gains and the flux calibrator's bandpass, and divines a polynomial in log frequency against log flux, casting out outliers as it goes. The phase calibrator is then summoned with that spectrum as its model, ready to serve as a bandpass calibrator.

- **Ingredients:** `FluxCal`, `PhaseCal`, `CorrProds`, `CalUvLim`, `CalTimeAvg`, `SpecPoly`, `SpecOutMad`
- **Reagents:** `U/R.ms`, `U/R_ch0.fl`, `U/R_bpcal_F.bp`
- **Yield:** `U/R_npcal_P.ms` (wiped first by `--obliviate`), `U/pcal_R_specfit.txt` (fit coefficients), `L/pcal_R_specfit.png`, `U/R_bpcal_P.ms` (with model)

### `extarget` — the Summoning of the Target

Applies the gain and bandpass bindings to the target and summons it into its own file. The bandpass comes from the phase calibrator when `PhaseBpCal` is `True`, otherwise from the flux calibrator.

- **Ingredients:** `TargetName`, `TarUvLim`, `CorrProds`, `PhaseBpCal`, and `PhaseCal` or `FluxCal`
- **Reagents:** `U/R.ms`, `U/R_ch0.fl`, `U/R_bpcal_P.bp` (or `U/R_bpcal_F.bp`)
- **Yield:** `U/R_T.ms` (always made afresh); the corrected column of `U/R.ms` for the target

### `flagtarget` — the Target Ward (*aNKflag*)

Wards the calibrated target with the `FlgNorm` rules in `uvbin` mode (grid `UgridTar` × `VgridTar`).

- **Ingredients:** `TargetName`, `FlgThreads`
- **Reagents:** `U/R_T.ms`
- **Yield:** flags in `U/R_T.ms`; `U/R_T.fits`, `U/R_T_f.fits`, `U/R_T_f.ms`; log `L/target_T_log.txt`

### `avgtarget` — the Shrinking Charm

Shrinks the target by averaging `TarChanAvg` channels (and `CalTimeAvg` in time, if set). Any earlier `I/vis_avg.*` is vanished first.

- **Ingredients:** `TarChanAvg`, `CalTimeAvg`, `TargetName`
- **Reagents:** `U/vis.ms` (from `extarget` and `flagtarget`)
- **Yield:** `I/vis_avg.ms`, `L/avgvis.png`

### `imgtarget` — the Revealing Charm

Reveals the sky over `ScalFreq`, using CASA `tclean` (widefield gridder, `mtmfs` deconvolver), or wsclean when `ClnWS: True`. It cleans inside `MaskFile` if one is given, otherwise inside a circle the size of the image.

- **Flourishes:** `-i <name>` (the image's name; `random` if omitted), `--save` (writes the model into the data, needed before `selfcal`), `--interactive` (CASA only)
- **Ingredients (CASA):** `TargetName`, `ScalFreq`, `ImgSize`, `CellSize`, `ImgUvLim`, `ImUvTaper`, `WprojPln`, `WtRobust`, `ImNiter`, `ClnSigma`, `DeconScls`, `SclBias`, `PreModel`, `MaskFile`
- **Ingredients (wsclean):** `ScalFreq`, `ImgSize`, `CellSize`, `ImgUvLim` (minimum and maximum), `WtRobust`, `ImNiter`, `ClnSigma` (auto-mask), `DeconScls`, `SclBias`, `FlgThreads`, `MaskFile` (`.fits` or `.mask`)
- **Reagents:** `I/vis_avg.ms` for every `vis`; `MaskFile`, if set
- **Yield (CASA):** `M/T_<name>.*` (`image.tt0`, `model.tt0/tt1`, `residual`, `psf`, `alpha`, …); with `--save`, the model column of each `I/vis_avg.ms`
- **Yield (wsclean):** `M/T_<name>-*.fits` (four output channels plus MFS); `wsclean.log` and temporary files in `cwd`

### `selfcal` — the Self-Binding

Binds the data to their own model: solves for gains against the model column over `ScalFreq`, with solution interval `ScalInt0`, and applies them. The binding is amplitude-and-phase unless the `-p` flourish restricts it to phase.

- **Flourishes:** `-p` (phase-only)
- **Ingredients:** `ScalFreq`, `ScalInt0`, `CalUvLim`, `RefAntenna`, `MinSNR`, `OutThresh`
- **Reagents:** `I/vis_avg.ms` with a model column (from `imgtarget --save`)
- **Yield:** `I/vis_avg.scal` (gain table), the corrected column of `I/vis_avg.ms`, `L/selfcal.png`

### `flagselfcal` — the Self-Calibrated Ward (*aNKflag*)

Wards the self-calibrated, averaged data with the `FlgNorm` rules in `uvbin` mode. This ward leaves no picture behind.

- **Ingredients:** `TargetName`, `FlgThreads`
- **Reagents:** `I/vis_avg.ms` with its corrected column
- **Yield:** flags in `I/vis_avg.ms`; `I/vis_avg.fits`, `I/vis_avg_f.fits`, `I/vis_avg_f.ms`; log `L/sc_target_T_log.txt`

### `getuvsub` — the Vanishing of the Continuum

Applies the self-calibration gains to the un-averaged target, predicts the final model (`tt0` and `tt1`) into its model column, and makes it vanish with `uvsub`.

- **Ingredients:** `FinImage`, `TargetName`, `ImgSize`, `CellSize`, `WprojPln`, `ImRobust`, `ImUvTaper`, `DeconScls`, `SclBias`
- **Reagents:** `U/uvis.ms`, `I/uvis_avg.scal` (from self-calibration), `M/FinImage.model.tt0` and `M/FinImage.model.tt1` (from `incendio`)
- **Yield:** model and corrected (residual) columns of `U/uvis.ms`; `I/uvis_uvsub.fits`; a throwaway `junk.*` image in `cwd`, vanished at the end

### `flaguvsub` — the Residual Ward (*aNKflag*)

Wards the residuals with the `FlgUvsub` rules in `uvbin` mode, then Hanning-smooths them and averages `FinChanAvg` channels. Without an aNKflag file the residuals pass through unwarded, under the same names.

- **Ingredients:** `TargetName`, `FlgThreads`, `FinChanAvg`
- **Reagents:** `I/uvis_uvsub.fits`
- **Yield:** `I/uvis_uvsub_f.fits` (flagged), `I/uvis_uvsub_f.ms`, `I/uvis_uvsub_f_avg.ms`; `L/caltar_uvsub.png`; log `L/uvsub_T_log.txt`

### `metronome` — the Time-Keeping Charm

Counts out the integration times of the first field and keeps every `TimeBins`-th tick.

- **Ingredients:** `TimeBins`
- **Reagents:** `I/uvis_uvsub_f_avg.ms`
- **Yield:** `I/uvis_uvsub_f_avg_mjds.txt` (two columns: time in seconds, MJD)

### `snapshot` — the Time-Turner

Turns back to each tick in turn and reveals the sky as it was then: one `tclean` image per timestamp over `TimgFreq`, each spanning the median tick spacing around its timestamp. `TavgChan ≤ 0` gives one continuum plane per tick; `TavgChan > 0` gives a channel cube with channels `TavgChan` wide. `TNImg ≥ 3` stops after that many ticks, for trial castings.

- **Ingredients:** `TargetName`, `TimgFreq`, `TimgSize`, `TcellSize`, `TphaseCen`, `FinUvLim`, `TwprojPln`, `TwtRobust`, `TimNiter`, `TinSigma`, `TclnGain`, `TavgChan`, `TNImg`
- **Reagents:** `I/uvis_uvsub_f_avg.ms`, `I/uvis_uvsub_f_avg_mjds.txt`
- **Yield:** `cwd/tcube_<k>.*` (or `cwd/tfcube_<k>.*` when `TavgChan > 0`), one CASA image set per tick

### `makefits` — the Binding of the Snapshots

Binds every snapshot and its PSF into one 4-D cube (time, frequency, y, x) with a `TIME` table, plus a matching PSF cube cropped to `TpsfSize`. The loose snapshots and temporary `.npy` files are then vanished, so cast it from the same `cwd` as `snapshot`.

- **Ingredients:** `TavgChan`, `TNImg`, `TpsfSize`
- **Reagents:** `I/uvis_uvsub_f_avg_mjds.txt`; `cwd/tcube_<k>.image` and `.psf` (or `tfcube_<k>`)
- **Yield:** `O/C/uvis_uvsub_f_avg_tcube.fits` and `O/C/uvis_uvsub_f_avg_tcube_psf.fits` (`_tfcube` when `TavgChan > 0`)

<br>

## Advanced spells and charms 

Advanced spells should NOT be attempted before passing your O.W.L.s. Each does a larger, self-contained piece of work: transfiguring the raw data in one go, summoning sources, judging convergence, or forging the final images.

### `veraverto` — Vera Verto, the Goblet Transfiguration

_Visibilities Extracted from Raw Archives Via Elegant Reformatting and Trimming Operations_: An advanced spell that works `fitstoms` and `initrawms` as one transfiguration: the raw GMRT FITS file goes in and a cleansed, trimmed, averaged `U/R.ms` comes out, with portraits of its two smallest fields drawn. If `U/R.ms` already exists the spell stops after the first half, so an already-cleansed MS is never trimmed and averaged twice; add `--obliviate` to transfigure afresh from the raw file. A Patronus appears when it is done.

- **Flourishes:** `--obliviate` (wipe the existing `U/R.ms` and start again)
- **Ingredients:** `RawDir`, `RawUvFile`, `RawFlagFiles`, `ReducedName`, `CalScanEnd`, `FreqRange`, `CorrProds`, `IniChanAvg`
- **Reagents:** `RawDir/RawUvFile.fits`; any GMRT flag files in `RawFlagFiles`; the RFI file (`rfifile` in the `.con`)
- **Yield:** `U/R.ms` (imported, flagged, trimmed and averaged), `U/R.ms.listobs`, `L/rawspec_R.png`

### `accio` — the Summoning Charm

_Accumulate Continuum Components in Image Output_: Summons every source out of an image: exports it to FITS and lets PyBDSF find the islands of emission, writing a mask around them and a catalogue of Gaussians.

- **Flourishes:** `-i <name>` (needed in practice)
- **Ingredients:** `TargetName`, `PeakThresh`, `IslThresh`
- **Reagents:** `M/T_<name>.image.tt0`
- **Yield:** `M/T_<name>.fits`, `M/T_<name>_src_mask.fits`, `M/T_<name>_src_mask.mask` (CASA mask), `M/T_<name>_srcat.fits` (Gaussian catalogue)

### `scourgify` — the Scouring Charm

_Scrutinize Calibration Outputs and Ultimate Robustness of Gains with Image Files Yielded_: Scours two images for any remaining difference: the noise in a central box and in their difference, then the positions and peak fluxes of the brightest compact sources. It pronounces whether self-calibration has converged.

- **Flourishes:** `-i <new name>` and `-j <old name>` (both required)
- **Ingredients:** `TargetName`, `CenFrac`, `TolRms`, `TolFrac`, `MaxSrcs`, `TolPos`, `TolPeak`
- **Reagents:** `M/T_<new>.image.tt0` and `M/T_<old>.image.tt0`, with both `_srcat.fits` catalogues (cast `accio` on each first)
- **Yield:** none but its verdict, printed on screen

### `incendio` — the Fire-Making Spell

_Image Normal Continuum Emission using Nice Data from Interferometric Observations_: Forges the final continuum image (`mtmfs`, over `FinalFreq`) and sets its model into the data. It then exports the image and its spectral-index maps and catalogues every source with PyBDSF. The same is done for each pair of neighbouring frequencies in `SubRanges`; fewer than three values means no sub-band images.

- **Ingredients:** `FinImage`, `TargetName`, `FinalFreq`, `FinUvLim`, `ImRobust`, `FiNiter`, `FinSigma`, `ImgSize`, `CellSize`, `WprojPln`, `DeconScls`, `SclBias`, `ImUvTaper`, `FinIslThresh`, `FinPixThresh`, `SubRanges`
- **Reagents:** `I/vis_avg.ms` for every `vis`, already self-calibrated
- **Yield:**
  - `M/FinImage.*` (CASA image set) and the model column of each `I/vis_avg.ms`
  - `O/FinImage_continuum.fits`, `O/FinImage_alpha.fits`, `O/FinImage_alpha_error.fits`, `O/FinImage_src_catalogue.fits` (source list)
  - for each sub-band: `M/FinImage_sub_<lo>_<hi>.*`, `O/FinImage_sub_<lo>_<hi>.fits`, `O/FinImage_sub_<lo>_<hi>_src_cat.fits`

## Dangerous spells and curses ( Extreme caution recommended !! )

Dangerous spells and curses weave several spells into one casting and run unattended, so a mistake in the parameter file runs on for a long time; do not attempt them before passing your N.E.W.T.s. Each uses the ingredients of every spell it weaves plus the extra ones listed, needs only the reagents of its first step, and leaves the yield of every step behind. None weaves in `fitstoms` or `initrawms`: cast those, or `veraverto`, first.

### `crucio` — the Cruciatus Curse

_Calibrate Response for an Uncorrupted Channel Isolated from Observation_: Puts the calibrators through the single-channel ordeal: distils, names and binds them, then wards and binds them again, `CalIter` times over.

- **Weaves:** `makech0` → `fluxch0` → `CalIter` × (`flagch0` → `calch0`)
- **Extra ingredients:** `CalIter`
- **Reagents:** `U/R.ms`
- **Yield:** that of the spells it weaves, chiefly `U/R_ch0.fl`

### `defodio` — the Gouging Spell

_Determine Effects of Frequency Ousting Detected Interference in Observation_: Gouges the shape of the band out of the flux calibrator, warding and binding `BpIter` times; with `PhaseBpCal`, it then does the same on the phase calibrator after divining its spectrum.

- **Weaves:** `exbpcal` → `BpIter` × (`flagbpcal` → `calbpcal`); if `PhaseBpCal`: `modpcalspec` → `BpIter` × (`phflagbpcal` → `phcalbpcal`)
- **Extra ingredients:** `BpIter`, `PhaseBpCal`
- **Reagents:** `U/R.ms`, `U/R_ch0.fl`
- **Yield:** that of the spells it weaves, chiefly `U/R_bpcal_F.bp` (and `U/R_bpcal_P.bp`)

### `confringo` — the Blasting Curse

_Calibrate Observation for Normal and Frequency Response of the Instrument with Natural Good Objects_: Blasts through the whole calibration in one casting, from the cleansed MS to a calibrated, warded target.

- **Weaves:** `crucio` → `defodio` → `extarget` → `flagtarget`
- **Extra ingredients:** those of `crucio` and `defodio`
- **Reagents:** `U/R.ms`
- **Yield:** that of the spells it weaves, chiefly `U/R_T.ms`

### `imperio` — the Imperius Curse

_Iterative Mapping of Persistent Emission in Radio using Interferometric Observations_: Takes command of self-calibration and drives it, round after round, until the image stops changing.

- **Weaves:** `avgtarget` → repeated rounds of `imgtarget`, `accio`, `scourgify`, `selfcal` and `flagselfcal` (the ritual below)
- **Flourishes:** `--interactive`; `--obliviate` (first ward only)
- **Extra ingredients:** `MaxIter`, `PcalIntMin`, `APcalInt`
- **Reagents:** `U/vis.ms`
- **Yield:** `I/vis_avg.ms` (self-calibrated), `I/vis_avg.scal`, and `M/T_fscal_<n>.*` with their FITS images, masks and catalogues

**How the ritual runs**

The ritual always reveals with CASA, even when `ClnWS` is `True`.

1. Ward `I/vis_avg.ms` (as `flagselfcal`), reveal `M/T_fscal_0` without a source mask, and cast `accio` on it.
2. For attempt *n* = 1, 2, …: reveal `M/T_fscal_<n>` with its model set into the data, cleaning inside `M/T_fscal_<n−1>_src_mask.mask` (or `MaskFile`, if that file exists); cast `accio`.
3. From *n* = 2, scour `fscal_<n>` against `fscal_<n−1>` (the `scourgify` test). Convergence in phase mode moves the ritual on to amplitude-and-phase; convergence in amplitude-and-phase ends it after this attempt.
4. Self-bind and ward again. Solution interval: `ScalInt0` on the first attempt, `PcalIntMin` thereafter, `APcalInt` in amplitude-and-phase mode.

Phase mode yields to amplitude-and-phase after `MaxIter[0]` attempts, and the ritual ends after `MaxIter[0] + MaxIter[1]` attempts in all. Each attempt leaves `M/T_fscal_<n>.*`, `M/T_fscal_<n>.fits`, `_src_mask.fits`, `_src_mask.mask` and `_srcat.fits`.

### `reducto` — the Reductor Curse

_Reduce entire dataset to usable calibrated target outputs_: Reduces the whole observation to finished continuum images in one casting: calibration, self-calibration and the final images.

- **Weaves:** `confringo` → `imperio` → `incendio`
- **Extra ingredients:** those of `confringo` and `imperio`
- **Reagents:** `U/R.ms`
- **Yield:** that of the spells it weaves, chiefly `O/FinImage_*.fits`

### `rictusempra` — the Tickling Charm

_Remove Image Components Through Uv Subtraction and Endeavour Mitigation of Persistent Radio Aberrations_: Tickles the steady continuum out of the visibilities and wards what is left.

- **Weaves:** `getuvsub` → `flaguvsub`
- **Extra ingredients:** none
- **Reagents:** `U/uvis.ms`, `I/uvis_avg.scal`, `M/FinImage.model.tt0` and `.tt1`
- **Yield:** that of the spells it weaves, chiefly `I/uvis_uvsub_f_avg.ms`

### `petrificus` — Petrificus Totalus, the Full Body-Bind

_Produce and Encapsulate Time Resolved Images into a Fits Image by Combining Unique Snapshots_: Freezes every moment of the residual sky and binds them all into one cube.

- **Weaves:** `metronome` → `snapshot` → `makefits`
- **Extra ingredients:** none
- **Reagents:** `I/uvis_uvsub_f_avg.ms`
- **Yield:** that of the spells it weaves, chiefly `O/C/uvis_uvsub_f_avg_tcube.fits` and `_psf.fits`