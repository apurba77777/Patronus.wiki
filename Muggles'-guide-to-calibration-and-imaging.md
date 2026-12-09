This guide takes one GMRT observation from the raw FITS file to a FITS time cube, one muggle-friendly spell at a time, so you can look at the result of every step before casting the next.

## Before you begin

You need the pipeline installed, a run directory of its own, and three parameter files filled in for your observation.

1. **Environment.** Activate the Python environment built from `templates/basilisk.txt` and point `PATRONUSPATH` at the folder that contains `Patronus/`.

2. **Run directory.** Cast every spell from an empty directory used only for this observation. Several spells leave scratch files there (`ankscratch/`, `glogout.dat`, snapshot images), and `snapshot` and `makefits` must be cast from the same place.

3. **Parameter files.** Copy `config_sample.con`, `parfile.yml`, `ankpar.yml` and `rfifile.txt` from `templates/` and edit them. The `.con` file names the other three, without their extensions. Check in particular `RawDir`, `RawUvFile`, `ReducedName`, `TargetName`, `FluxCal`, `PhaseCal` and `FreqRange`, and that `SingleChan`, `ScalFreq`, `FinalFreq` and `TimgFreq` lie inside `FreqRange`.
4. **Log file.** `--flagrate` also writes everything printed to the log file named in the `.con`, so you keep a record of the whole reduction.

**Try these two simple spells before anything else.**

```bash
spell lumos      # list the spells the wand knows
spell revelio    # print the parameter file as the wand reads it
```

`revelio` is your proof that the input YAML is valid and says what you meant. It also creates every working directory. Cast it again whenever you edit the parameter file during the reduction; the steps below remind you where.

Plots and aNKflag logs go to `WorkDir/LogDir`. Look at them after each step: they are how you catch a problem before it spreads into later steps.

## Step 1 — Raw FITS to a clean Measurement Set

This step turns `RawDir/RawUvFile.fits` into `UvMsDir/<ReducedName>.ms`, then flags the obvious problems and keeps only the band and polarisations you want.

```bash
spell fitstoms
```

Check:

- `UvMsDir/<ReducedName>.ms.listobs`: are the field names, scans and frequencies what you expected? The names must match `FluxCal`, `PhaseCal` and `TargetName` exactly.
- `LogDir/rawspec_<ReducedName>.png`: raw amplitude (log scale) and phase against frequency for the two smallest fields. Use it to choose `FreqRange` and the RFI ranges in `rfifile.txt` before the next spell. A boxed "file is strange" warning means fewer than two fields hold data; stop and check the raw file.

If you change `FreqRange` or anything else in the parameter file now, cast `spell revelio` again.

```bash
spell initrawms
```

This flags autocorrelations, the first and last `CalScanEnd` seconds of every scan and the RFI ranges, then keeps `FreqRange` and `CorrProds` and averages `IniChanAvg` channels. It **overwrites** `<ReducedName>.ms` in place: to redo it, start again from `spell fitstoms --obliviate`.

## Step 2 — Gain calibration on a single channel

The antenna gains are solved on one clean channel near `SingleChan`, for both calibrators. Use the following spells to initialize single channel calibration:

```bash
spell makech0        # extract the channel nearest SingleChan for both calibrators
spell fluxch0        # set the flux calibrator's model 
```

Inspect the single channel file. Use the following spells to flag RFI and (re)calculate the gains:

```bash
spell flagch0        # aNKflag the two calibrators 
spell calch0         # solve and apply the gains; set the phase calibrator's flux
```
Repeat this until you are happy with the calibrated visibilities and/or the gain solutions.

Check after each pass:

- `LogDir/cal_ch0.png`: the flagged calibrators. Amplitude against uv distance should be flat for a point-like calibrator, and the phases should scatter around zero.
- `LogDir/cal_<ReducedName>_ch0.png`: the gain solutions. Look for antennas with jumps or with no solutions at all.
- The printed `fluxscale` result: the phase calibrator's flux density should settle down from one pass to the next. When it stops changing, stop repeating.

The result you need for the next step is `UvMsDir/<ReducedName>_ch0.fl`. If `makech0` refuses because the file already exists, cast it with `--obliviate`.

## Step 3 — Bandpass calibration

The bandpass, the shape of each antenna's response across frequency, is solved on the flux calibrator. If `PhaseBpCal: True`, it is solved again on the phase calibrator, which usually lies much closer to the target on the sky. 

**3a. Flux calibrator**

```bash
spell exbpcal        # apply the gains and extract the flux calibrator, with its model
```

Inspect the calibrator file. Use the following spells to flag RFI and (re)calculate the bandpass:

```bash
spell flagbpcal      # aNKflag the flux calibrator 
spell calbpcal       # solve and apply the bandpass
```
Repeat this until you are happy with the calibrated visibilities and/or the bandpass solutions.

Check `LogDir/bpcal_<FluxCal>_calibrated.png` (amplitude and phase against uv distance and frequency) and `LogDir/bpcal_<ReducedName>_<FluxCal>.png` (the bandpass solutions). After calibration the spectrum should be flat.

**3b. Phase calibrator** (only if `PhaseBpCal: True`)

Calculate the phase calibrator's spectrum and set it as the model using:

```bash
spell modpcalspec    # fit the phase calibrator's spectrum 
```

Check `LogDir/pcal_<ReducedName>_specfit.png`: the polynomial (order `SpecPoly`) should follow the measured spectrum. If it does not, change `SpecPoly` or `SpecOutMad`, cast `spell revelio`, then cast `spell modpcalspec --obliviate`.


Inspect the calibrator file. Use the following spells to flag RFI and (re)calculate the bandpass:

```bash
spell phflagbpcal    # aNKflag the phase calibrator
spell phcalbpcal     # solve and apply its bandpass
```
Repeat this until you are happy with the calibrated visibilities and/or the bandpass solutions.

Check `LogDir/bpcal_<PhaseCal>_calibrated.png` and `LogDir/bpcal_<ReducedName>_<PhaseCal>.png` as for the flux calibrator.

## Step 4 — The calibrated target

The gains and the bandpass are applied to the target, which is then extracted into its own file and flagged.

```bash
spell extarget       # apply gains + bandpass; extract UvMsDir/<ReducedName>_<TargetName>.ms
spell flagtarget     # aNKflag the target 
```

`extarget` takes the bandpass from the phase calibrator when `PhaseBpCal: True`, otherwise from the flux calibrator, and always writes the target file afresh. `flagtarget` makes no plot; read its log, `LogDir/target_<TargetName>_log.txt`, to see how much was flagged.

The target file `UvMsDir/<ReducedName>_<TargetName>.ms` is the end of calibration and the start of imaging.

## Step 5 — Self-calibration by hand

Self-calibration improves the gains using a model of the target field itself: image, solve against the image's model, flag, image again, and stop when the image no longer changes. Start with phase-only rounds, then finish with one or two amplitude-and-phase rounds.

**5a. Average the target** (once)

```bash
spell avgtarget      # average TarChanAvg channels -> ImgUvDir/<ReducedName>_<TargetName>_avg.ms
```

Check `LogDir/avgvis.png`.

**5b. The first image**

```bash
spell imgtarget -i sc0 --save    # image over ScalFreq; --save writes the model into the data
spell accio -i sc0               # find sources: mask and catalogue for this image
```

Look at `ImgDir/<TargetName>_sc0.fits` in your favourite viewer. Every round below gets a new name (`sc1`, `sc2`, …), so you can compare them later.

**5c. Phase-only rounds.** Repeat this block, raising the number each time:

```bash
spell selfcal -p                 # phase-only solutions at interval ScalInt0; apply them
spell flagselfcal                # aNKflag the self-calibrated data
spell imgtarget -i sc1 --save    # new image and model
spell accio -i sc1
spell scourgify -i sc1 -j sc0    # compare the new image (-i) with the previous one (-j)
```

- Always give `-p` here. Without it, `selfcal` solves for amplitude as well, which is too early while the model is still rough.
- Check `LogDir/selfcal.png` after each `selfcal`: the phase solutions should be smooth in time.
- After the first round, shorten the solution interval: set `ScalInt0` to the template's `PcalIntMin` value (`50s`) and cast `spell revelio`.
- Optional: to clean only where `accio` found emission, set `MaskFile` to the previous round's mask, for example `<WorkDir><ImgDir><TargetName>_sc1_src_mask.mask`, and cast `spell revelio`. Leave it as `Null` to clean the whole image.
- Stop when `scourgify` reports convergence, or after about `MaxIter[0]` (6) rounds.

**5d. Amplitude-and-phase rounds.** Set `ScalInt0` to a long interval (the template's `APcalInt`, `500s`), cast `spell revelio`, then repeat once or twice:

```bash
spell selfcal                    # amplitude and phase (no -p)
spell flagselfcal
spell imgtarget -i sc7 --save
spell accio -i sc7
spell scourgify -i sc7 -j sc6
```

Note the name of your last, converged image (here `sc8`, say). Step 6 uses its model, and `ImgUvDir/<ReducedName>_<TargetName>_avg.scal` now holds the final self-calibration solutions.

## Step 6 — Continuum model and its subtraction

To find transients, the steady sky is removed from the visibilities, leaving only what changes. `getuvsub` subtracts the model stored as `ImgDir/<FinImage>.model.tt0` and `.tt1`, which is exactly what `imgtarget` writes. So the last self-calibration image can serve as the continuum model, with no advanced spell needed.

1. Set `FinImage` to the full name of your last image from step 5, for example `J1832_sc8`, and cast `spell revelio`. `ImgSize`, `CellSize` and `WprojPln` must stay as they were when that image was made.
2. Subtract the model and flag what is left:

   ```bash
   spell getuvsub     # apply the self-cal gains to the full-resolution target; subtract the model
   spell flaguvsub    # aNKflag the residuals (FlgUvsub rules); Hanning-smooth; average FinChanAvg channels
   ```
3. Check `LogDir/caltar_uvsub.png`. The residual amplitudes should look like noise, with no structure left in uv distance.

The result is `ImgUvDir/<ReducedName>_<TargetName>_uvsub_f_avg.ms`.

Note: the self-calibration image covers only `ScalFreq`, so outside that range the model relies on its spectral index (`tt1`). If residual continuum remains across a wide band, the advanced spell `incendio` makes a full-band model over `FinalFreq`: set `FinImage` to a new name (for example `J1832_final`), cast `spell revelio` and `spell incendio`, then repeat this step.

## Step 7 — Snapshots and the FITS time cube

The residuals are imaged at every timestamp and the images are bound into one 4-D FITS cube (time, frequency, y, x), with a matching PSF cube. Cast these spells from the run directory, since the snapshot images are written there.

1. **List the timestamps.**

   ```bash
   spell metronome    # -> ImgUvDir/<ReducedName>_<TargetName>_uvsub_f_avg_mjds.txt
   ```

   With `TimeBins: 1` every integration gets its own image; `TimeBins: 2` keeps every second timestamp, so each image spans two integrations.
2. **Make a trial cube.** Imaging every timestamp can take hours, so check the settings on a few first. Set `TNImg: 3` and cast `spell revelio`, then:

   ```bash
   spell snapshot     # three snapshot images, tcube_0 ... tcube_2, in the run directory
   spell makefits     # bind them into a small cube in OutDir/CubeDir; the snapshots are then removed
   ```

   Open the trial cube and check the image size, the pixel size and the noise. `TavgChan: -1` gives one continuum plane per timestamp; a positive `TavgChan` gives channel cubes that many channels wide.
3. **Make the full cube.** Set `TNImg: -1`, cast `spell revelio`, then cast `spell snapshot` and `spell makefits` again.

The result is `OutDir/CubeDir/<ReducedName>_<TargetName>_uvsub_f_avg_tcube.fits` and `…_tcube_psf.fits` (`_tfcube` when `TavgChan` is positive): the FITS time cube, ready for `cast.sh`.

## When a step goes wrong

Fix the parameter file, cast `spell revelio` to confirm the change, and cast the step again. Most spells simply replace their earlier results. A few protect what they made last time and need the `--obliviate` flourish (the obliviate charm) to start afresh:

| Spell | Without `--obliviate`, if its output exists | To redo it |
| --- | --- | --- |
| `fitstoms` | Does nothing | `spell fitstoms --obliviate`, then `spell initrawms` again |
| `initrawms` | Works on the already-cleansed MS a second time | Start from `spell fitstoms --obliviate` |
| `makech0` | Refuses | `spell makech0 --obliviate` |
| `modpcalspec` | Reuses the old phase-calibrator scans | `spell modpcalspec --obliviate` |
| `imgtarget` | Builds on the image of the same name | Use a new `-i` name instead |

Two rules keep a reduction consistent:

- **Redo everything downstream.** Every step builds on the ones before it, so after redoing a step, cast all the later steps again in order. A new bandpass, for instance, means a new `extarget`, `flagtarget` and self-calibration.
- **Keep the log.** With `--flagrate` in the `spell` shortcut, everything printed goes to the log file named in the `.con`. When something looks wrong, the warnings there usually say why.