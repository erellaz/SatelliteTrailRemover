# Desat for PixInsight

A PixInsight script (PJSR) that removes satellite trails from **registered sub-exposures** by comparing each sub with a reference stack. That referenced stack should be computed with a high rejection clipping (eg: Windsorized Sigma Clipping with 2.5 sigma, data dependant), so it is clean, with no satellite trails. Then the script cleans the trails out of each afected lights, in a corridor along each trail, performing adaptive subtraction so the underlying data is not affected. Then you can integrate those cleaned lights again, but with no (or a very gentle) pixel rejection and keep the faint signal without trails showing.

Version 3.3 · Author: Erellaz · License: MIT

## How it works

1. **Adaptive match.** The reference stack is fitted to each sub with a smooth local gain and offset, to absorb transparency and sky-background changes. The fit uses windowed least squares with a gain prior and sigma clipping.
2. **Residual.** The sub minus the matched stack. The scene cancels out, and a trail, which is absent from the stack, stands out.
3. **Frame-level detection.** A matched-filter line search (Radon transform of the binned, cleaned residual, z = line sum / √length) finds long trails down to about 0.2σ per pixel. A test for elongated blobs catches short trails, for example across a corner of the frame. Frames without a trail are left untouched.
4. **Removal.** Bright trail cores are replaced pixel by pixel by the matched stack, which also follows flares. Faint trails are removed with a model averaged along the track, which keeps the sub's own noise. The corridor around each line follows the measured cross-profile of the trail, so **double trails** (satellites in formation, aircraft with two lights) are removed whole. Stars, saturated cores, and halos of bright stars are protected by structure, brightness and saturation tolerances.
5. **Wide trails** (3.0, option *Follow faint trail wings*, on by default). A bright trail has faint wings far wider than its core: with 2.9, bright trails left up to 0.3σ per pixel just outside the corridor, fading over the next 50 px or so. Each detected line is widened until its mean cross-profile, measured over the whole line, drops to the noise (up to *Max wing width*, 120 px). The local gain and offset are then fitted again with the trails left out, since the first fit had absorbed part of the wings. The along-track model is guarded against stars at the corridor edges, which would otherwise be smeared along the track and subtracted as dark spots or streaks.
6. **Saturated trails** (3.1, option *Remove saturated trails*, on by default). A trail bright enough to saturate the sensor used to stay in the frame: the saturation guard protected every saturated pixel, because the residual of a saturated star core means nothing. Now a patch saturated in the sub but not in the stack is protected only if it lies on a star of the stack (at least half of its pixels well above the local sky of the stack). Any other saturated patch is on the sky: the sub holds no information there, so it is replaced by the matched stack, like any bright trail core, even close to a star. A saturated patch at least 50 px long counts as a detected trail by itself, so a short saturated segment that the line and blob tests miss is still removed. Pixels saturated in the stack stay protected.
7. **Fewer false detections** (3.2, options *Reject edge artifacts* and *Reject diffraction spikes*, on by default). A registered frame often falls off over its last 100 px or so before its registration border; the local match leaves a faint positive band at the start of that fall-off, parallel to the border, which the line search took for a trail. A detected line is now rejected when, over at least 60 % of its length, there is no data within 160 px on one side of it, or when it stands above the sky on one side only (a step). Diffraction spikes are no longer removed as trails (see 9). The edge and spike tests were suggested by those of [StarlinkSweeper](https://github.com/jps-34/StarlinkSweeper).
8. **Trail extent** (3.3, option *Stop line removal where the trail ends*, on by default). A line is searched across the whole frame, and up to 3.2 it was also removed from one edge of the frame to the other. Where a trail starts or stops inside the frame, the along-track model then ran over the empty rest of the line and removed the positive half of the noise there. The trail's level is now measured every 64 px along the line, with the line's own cross-profile as a matched filter. A stretch at either end is left untouched when it is at least 1024 px long, holds no bright part, and is clearly fainter than the rest of the trail (its median level below the largest of 2 noise units, 3 % of the rest and 0.03σ per pixel, and 2 noise units below the rest). 256 px are kept beyond the cut. A faint, noisy line whose end cannot be told from the rest is removed whole, as before.
9. **Diffraction spikes** (3.2, improved in 3.3, option *Reject diffraction spikes*, on by default). Spikes are centrosymmetric, so all spike directions show around the stars saturated in the stack as peaks of the angular profile that appear on both sides of the star. They are measured there, whatever the number of spikes and their angles: 4 at 90° (two vanes), 6 at 60° (three vanes), 6 + 2 (segmented mirror with a strut). A refractor shows none, and the test is then off. Registration undoes a camera rotator's tolerance, but a telescope can have one spike orientation per side of the meridian (1.4° on the NGC 1760 data). So each frame's own rotation is measured too, from its spikes around the same stars. Only a line or blob within 0.5° of one of the frame's spike directions is checked. It is a spike, and is not removed, when it passes through a star saturated in the stack, its signal stays within 1500 px of that star, and the residual is bright on both sides of the star (a trail that ends at the star is one-sided).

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

*Reject edge artifacts* and *Reject diffraction spikes* (in *Trail Detection*) are on by default. Turn both off, and *Stop line removal where the trail ends* too, to get the 3.1 results exactly. *Stop line removal where the trail ends* alone off removes every line from one edge of the frame to the other, as 3.2 did.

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

### Version 3.2 (fewer false detections)

3.2 was tested in the same Node.js harness on the 69 frames of NGC 1760 that 3.1 modified or that hold a satellite
trail, but has not yet run inside PixInsight. Each detection had been classified beforehand by a test independent of
Desat, on the residual of the frame minus a high-rejection stack (a satellite is coherent along its whole track and
never repeats from frame to frame).

- **Lines along the data border:** 3.1 removed a faint line along the bottom of 27 frames (OIII, Blue, Green, Lum),
  the same place in every frame. These frames fall off over their last 100 px or so before a registration border
  tilted by about 1°; the local match leaves a faint positive band at the start of that fall-off, 42 to 109 px
  inside the border. 3.2 rejects all 31 such lines (two in 4 of the frames). On their sampled length, 69 % to 100 %
  had no data within 160 px on one side; on the satellite trails, 40 % at most.
- **One more edge line**, along the top of a Lum frame (y ≈ 54), is rejected too. The independent test had counted
  it as a satellite, but it is an artifact of the debanding: the same registered frame without debanding shows
  nothing there (−0.08σ against +0.33σ).
- **Diffraction spikes:** the 3 spike blobs of the bright star at (2186, 1268), in meridian-flipped Lum frames, are
  rejected, and no other blob.
- **No satellite trail lost:** every other satellite detected by 3.1 is still detected.
- **One-sided steps:** no line of these frames was rejected by this test alone; it is checked on synthetic steps
  (`tests/test_false_detections.js`).
- **Unchanged elsewhere:** of the 69 frames, 48 are still modified (3.1: 69). The 41 frames where nothing was
  rejected are bit-identical to 3.1, and so are 12 frames run with both options off.
- **Still detected (not satellites):** a static vertical line through the bright star in one Red frame (a spike,
  rejected by 3.3), two blobs on the first row of the frame, two lines without trail signal, and a spike segment
  lying inside a satellite's corridor.

### Version 3.3 (trail extent, spike directions)

3.3 was tested in the same Node.js harness on the 48 frames of NGC 1760 in which a WBPP run of 3.2 (inside
PixInsight) had found a trail, but has not yet run inside PixInsight itself.

- **Trails that stop inside the frame:** in 3 frames, 3.2 removed a line over 1,900 to 5,700 px where the frame holds no
  trail: two trails that stop in the middle of the frame (Lum, Green) and one that starts there (Lum). 3.3 stops the
  removal where the trail ends. On the pixels 3.3 no longer touches (69,000 to 448,000 per frame), 3.2 had removed
  0.07σ to 0.14σ per pixel on average: noise, not trail.
- **Diffraction spike in a meridian-flipped frame:** the line 3.2 removed along the vertical spike of the bright star at
  (2186, 1268) in a Red frame, taken after the meridian flip, is rejected. The Red stack shows spike directions at
  89.6°, 179.0° and 0.5° (the last two are the two sides of the meridian, 1.5° apart; the registration matrices give
  1.4° between the two sides); this frame's spikes, measured from the frame itself, are rotated by +0.95° from the
  stack's, and the line runs at 90.5°. The residual is bright on both sides of the star (1.2σ and 1.0σ per pixel).
- **No trail lost:** every other line and blob is still detected, and the 44 other frames are bit-identical to 3.2.
  Two faint, wide lines (z 16.5 and 16.6) whose ends cannot be told from the rest are removed whole, as with 3.2.
- **Spike pattern:** found in the stacks of Lum, Red, Green, Blue and Hα (2 or 3 directions); none in OIII and SII,
  where the spike test is then off.
- **Synthetic tests** (`tests/test_extent_spikes.js`): patterns of 4, 6 and 6 + 2 spikes at arbitrary angles are found
  to 0.01°, a frame rotation of −0.8° or +1.4° to 0.01°, and a short trail that ends at a saturated star along a spike
  direction is still removed (3.2 dropped it as a spike).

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
| 3.3 | Trail extent (option *Stop line removal where the trail ends*, on by default): a line is removed only where its trail is. Diffraction spikes: spike directions measured in the stack (any number, any angles) and each frame's rotation, lines checked as well as blobs but only along those directions, residual required on both sides of the star. |
| 3.2 | Fewer false detections (options *Reject edge artifacts* and *Reject diffraction spikes*, on by default): lines along the border of the data and one-sided steps are not trails; short blobs on the axis of a star saturated in the stack are diffraction spikes. Edge and spike tests suggested by StarlinkSweeper. Off = 3.1 results. |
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
