# Desat for PixInsight

A PixInsight script (PJSR) that removes satellite trails from **registered sub-exposures** by comparing each sub with a reference stack. That referenced stack should be computed with a high rejection clipping (eg: Windsorized Sigma Clipping with 2.5 sigma, data dependant), so it is clean, with no satellite trails. Then the script cleans the trails out of each afected lights, in a corridor along each trail, performing adaptive subtraction so the underlying data is not affected. Then you can integrate those cleaned lights again, but with no (or a very gentle) pixel rejection and keep the faint signal without trails showing.

Version 3.1 · Author: Erellaz · License: MIT

## How it works

1. **Adaptive match.** The reference stack is fitted to each sub with a smooth local gain and offset, to absorb transparency and sky-background changes. The fit uses windowed least squares with a gain prior and sigma clipping.
2. **Residual.** The sub minus the matched stack. The scene cancels out, and a trail, which is absent from the stack, stands out.
3. **Frame-level detection.** A matched-filter line search (Radon transform of the binned, cleaned residual, z = line sum / √length) finds long trails down to about 0.2σ per pixel. A test for elongated blobs catches short trails, for example across a corner of the frame. Frames without a trail are left untouched.
4. **Removal.** Bright trail cores are replaced pixel by pixel by the matched stack, which also follows flares. Faint trails are removed with a model averaged along the track, which keeps the sub's own noise. The corridor around each line follows the measured cross-profile of the trail, so **double trails** (satellites in formation, aircraft with two lights) are removed whole. Stars, saturated cores, and halos of bright stars are protected by structure, brightness and saturation tolerances.
5. **Wide trails** (3.0, option *Follow faint trail wings*, on by default). A bright trail has faint wings far wider than its core: with 2.9, bright trails left up to 0.3σ per pixel just outside the corridor, fading over the next 50 px or so. Each detected line is widened until its mean cross-profile, measured over the whole line, drops to the noise (up to *Max wing width*, 120 px). The local gain and offset are then fitted again with the trails left out, since the first fit had absorbed part of the wings. The along-track model is guarded against stars at the corridor edges, which would otherwise be smeared along the track and subtracted as dark spots or streaks.
6. **Saturated trails** (3.1, option *Remove saturated trails*, on by default). A trail bright enough to saturate the sensor used to stay in the frame: the saturation guard protected every saturated pixel, because the residual of a saturated star core means nothing. Now a patch saturated in the sub but not in the stack is protected only if it lies on a star of the stack (at least half of its pixels well above the local sky of the stack). Any other saturated patch is on the sky: the sub holds no information there, so it is replaced by the matched stack, like any bright trail core, even close to a star. A saturated patch at least 50 px long counts as a detected trail by itself, so a short saturated segment that the line and blob tests miss is still removed. Pixels saturated in the stack stay protected.

The full description, with equations, figures and validation, is in [`Desat_how_it_works.docx`](Desat_how_it_works.docx).

## Features

- **Interactive mode:** processes the selected open images in place, with undo (Ctrl+Z / History Explorer).
- **Batch mode:** processes a folder of FITS/XISF subs against an open stack. Outputs get a suffix (default `_detrailed`), and a CSV report is written.
- **WBPP mode:** cleans a WeightedBatchPreprocessing output folder in place, so that a new integration picks up the cleaned frames.
  - Reference: the full-size master of each group, `master/master<group>.xisf`.
  - For each cleaned frame in `registered/<group>`, the original is kept as `<name>.sat`. Frames without a trail are not touched.
  - A restore option puts the originals back.
- **Reporting:** FITS keywords `STRTRAIL`, `STRNLINE` and `STRZMAX` plus a `HISTORY` line in every processed frame, a console report per frame, and CSV reports.
- **Diagnostics:** residual, weight map, removed component and gain map images, plus an optional dump of every intermediate stage.
- **Collapsible dialog:** fits on laptop screens, and the layout is remembered.

## Installation

1. Copy `Desat.js` into a folder of your choice.
2. In PixInsight: **Script › Feature Scripts…**, click **Add**, select the folder, then **Done**.
3. Run it from **Script › BlackRig › Desat**.

Alternatively, use **Script › Execute Script File…** without installing.

## Usage

**Data.** Use registered, linear subs. The reference must be a full-size integration of the same frames, same filter and same geometry, ideally with pixel rejection. Don't use a cropped master such as WBPP's `_autocrop` file, and don't use unregistered frames.

**Interactive mode.**
1. Open the stack and the subs.
2. Run the script, choose the reference stack and select the subs.
3. For the first run, open *Diagnostic Outputs* and tick *Removed component*. It should show only the trail.

**After a WBPP run.**
1. Enable *WBPP Mode* (checkbox in its section bar) and select the WBPP output folder, the one that contains `registered` and `master`.
2. Execute.
3. Integrate `registered/<group>/*.xisf` with ImageIntegration. You can now use a gentler rejection. The `.sat` originals are not picked up, and the local-normalization files still match.

Before re-running WBPP itself on the same folder, restore the originals. WBPP re-registers frames whose registered file changed and would overwrite the cleaned frames.

The defaults are a good starting point. The main knob is **Line threshold (z)** (default 15). Lower it to catch fainter trails, raise it if frames get flagged without a visible trail.

*Remove saturated trails* (in the saturation guard settings) is on by default. Turn it off to protect every saturated pixel, as 3.0 did.

*Follow faint trail wings* (in *Trail Detection*) is on by default. Turn it off to get the 2.9 results exactly, for example to compare. *Max wing width* (default 120 px) limits how far a line may be widened.

## Results on real data

The script ran inside PixInsight (v2.7) in WBPP mode on 140 registered 102-Mpx frames of NGC 6729 in five filters. In one of those frames a double trail was only partly removed; v2.9 fixes this.

- **Cleaned:** 23 frames.
  - **20 frames** had real satellite trails, including faint ones the high-rejection integration did not reject. Nothing else in those frames was modified.
  - **3 Hα frames** were flagged because of a registration edge artifact in the first rows of the frame. The correction there is harmless.
- **Missed trails:** every trail visible in the rejection maps of the WBPP masters was detected.
- **Bright-trail corridors:** they match the surrounding sky level to within 0.001σ.
- **Speed:** about 1 minute per frame in PixInsight.

### Version 3.0 (wide trails)

3.0 was tested in a Node.js harness, which runs the script's own processing code on real frames, but has not yet run inside PixInsight. The data were 212 registered frames of NGC 1097 (11664×8750 pixels; Lum 104, Red 35, Green 36, Blue 37) from a WBPP run, each cleaned against the group's trail-free reference stack.

- **Same frames as 2.9:** 47 frames with a trail, 53 lines. The 165 frames without a trail are not modified.
- **Leftover trail light:** measured as the cross-track profile of the cleaned frame minus the matched reference, averaged along each line, in noise units of one pixel. On the 36 lines of a 34-frame test set, the median leftover in the wings fell from 0.041σ to 0.026σ per pixel, the worst from 0.31σ to 0.08σ, and the number of lines above 0.05σ (about where a leftover becomes visible) from 13 to 4. No line of the 212 frames is worse than with 2.9.
- **Visual review:** the cleaned frames were inspected by eye; a first version left small dark spots next to stars, which the star guard of the along-track model removes.
- **Speed:** about 50 % slower than 2.9 on frames with a trail (the match is fitted twice); unchanged on frames without a trail.
- **Bit-identical to 2.9** with *Follow faint trail wings* off.

### Version 3.1 (saturated trails)

3.1 was tested in the same Node.js harness, on registered frames of NGC 1760 (11664×8750 pixels), but has not yet run inside PixInsight. No frame of that set has a saturated trail, so saturated trails were added to 4 frames without a trail (2 Lum, 1 Red, 1 Hα) and clipped at 1, as the camera would: a full-length trail through a bright star, a faint trail with a saturated flare, and a short saturated segment at the frame edge.

- **3.0 left every saturated trail pixel** in the frame (82,000 to 84,000 per full-length trail), up to several thousand σ above the sky.
- **3.1 removes them.** The flare and the short segment are removed completely. Of a full-length trail, 1 to 37 saturated pixels stay, all in the core of the bright star it crosses. In Hα and Red they are where the stack is saturated too, so neither the sub nor the stack holds information there. In Lum the frame was already within 2 % of saturation there before the trail was added (0.935 on average; stack 0.90). Along the trail cores, the mean leftover is within ±0.8σ per pixel, and 0.1σ or less on the flare trail and the short segment. Just outside the cores (4 to 40 px), it is 0.05σ to 0.26σ.
- **Stars are not touched.** On all 314 frames of NGC 1760, the 9,623 star cores saturated in a frame but not in the stack stayed protected. They kept that status with a test five times stricter, and with 90 % of each patch required on a star instead of 50 %. The only saturated patches found on the sky were specks of 1 to 3 px (hot pixels, cosmic rays). They are replaced only inside a detected trail.
- **Frames without a saturated trail:** the result is the same as 3.0, except at such specks inside a detected trail. With an unsaturated control trail added to the same frames, 3.0 and 3.1 gave identical results.
- **Speed and memory:** unchanged (29.3 instead of 29.0 bytes per pixel on a frame with a saturated trail).

## Limitations

- **Drizzle:** this script cleans the registered frames only, and drizzle integration reads the calibrated frames, so trails
  come back in a drizzled stack. The WBPP pipeline builders (`Desat_WBPP.js` 1.5, `DebandDesat_WBPP.js` 1.1) also clean the
  frames drizzle reads.
- **Very faint or very short trails:** they can stay below the detection threshold. On the NGC 1097 frames, full-length trails fainter than about 0.1σ per pixel and trails shorter than about 2000 px were missed. Such faint trails mostly average out in the stack.
- **Bright light already in the reference:** a trail crossing a bright nebula or galaxy core is partly protected by the brightness tolerance.
- **Replaced pixels:** in fully replaced trail pixels, the frame carries the values of the matched stack, not an independent measurement. This is the case for every saturated trail pixel.
- **Trails across saturated stars:** where the stack itself is saturated, a saturated trail pixel cannot be repaired. The master is saturated there anyway. The unsaturated edges of a trail stay within about 10 px (*Saturation grow* plus the feather) of a star core saturated in the stack, or in the sub, as with any trail. A trail that saturates a star core only where it crosses it counts as a saturated star, and stays protected.

## Requirements

PixInsight with the PJSR runtime. The script is written in ECMAScript 5 and has no external dependencies. Tested with PixInsight 1.9.6 (WBPP 3.1.2) on Windows.

## Changelog

| Version | Changes |
|---|---|
| 3.1 | Saturated trails removed (option *Remove saturated trails*, on by default): a patch saturated in the sub only is protected only if it lies on a star of the stack; on the sky it is replaced by the matched stack, and a patch at least 50 px long is a detection by itself. Off = 3.0 results. |
| 3.0 | Wide trails (option *Follow faint trail wings*, on by default; *Max wing width* 120 px): each line widened down to the noise, match re-fitted without the trails, along-track model guarded against stars at the corridor edges. Off = 2.9 results. |
| 2.9 | Double and parallel trails: the corridor is measured on the cross-profile (±96 px), re-centred on the trail and includes parallel components; half-width up to 60 px. |
| 2.8 | Collapsible dialog sections with remembered layout; mode switches in the section bars. Processing unchanged. |
| 2.7 | WBPP mode (originals kept as `.sat`, restore option, CSV report). |
| 2.6 | Frame-level trail detection, removal of faint trails along the track, only detected trails modified, FITS keywords, batch report. |
| 2.5 | Brightness tolerance (halos and spikes of bright stars protected). |
| 2.3 | Noise-scaled gain prior (gain really fitted), saturation guard. |
| 2.0 | Adaptive subtraction of the matched stack, undo. |

## License

MIT. See [`LICENSE`](LICENSE).
