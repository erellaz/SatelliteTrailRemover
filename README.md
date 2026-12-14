[![DOI](https://zenodo.org/badge/github/1459103005.svg)](https://doi.org/10.5281/zenodo.25130870)  

# DebandDesat for PixInsight

Removes CMOS banding and satellite trails from your light frames, on frames you open yourself, in batch, or inside
WeightedBatchPreprocessing (WBPP):

- **Deband** removes row and column banding and periodic pattern noise in the Fourier domain, with star protection.
- **Desat** removes satellite trails from registered frames by comparing each frame with a trail-free stack of the
  same frames and subtracting only the trail.
- **DebandDesat_WBPP** runs both in WBPP: Deband before registration, Desat after it. **Deband_WBPP** runs Deband
  alone, and **Desat_WBPP** Desat alone.
- **AdaptiveSubtraction** removes an unwanted signal from an open image by subtracting a reference image or model of
  it (a star model, a trail, a gradient), matched to the image locally by robust least squares. It is interactive
  only: no batch mode, no WBPP step.

In WBPP (Pipeline tab › Pipeline builder) you select one builder: `Desat_WBPP.js` for trails only,
`Deband_WBPP.js` for banding only, `DebandDesat_WBPP.js` for both.

This repository is the complete release: every script and document of Desat, Deband and AdaptiveSubtraction.

Desat 3.2 · Desat_WBPP 1.7 · Deband 2.1 · DebandDesat_WBPP 1.3 · Deband_WBPP 1.0 · TrailBlink 1.2 · AdaptiveSubtraction 1.2 · Author: Erellaz · License: MIT

[![Watch the video: Deband and Desat in WBPP, then TrailBlink (2:35)](images/video_poster.jpg)](https://videopress.com/v/iJiMGTO4)

*Click the picture to watch the video (2 min 35 s, opens on VideoPress).*

Most of this page is the author's own explanation, also published on the blog: [Satellite Trail removal in PixInsight](https://erellaz.com/satellite-trail-removal-in-pixinsight/). The sections Requirements and test status, Files in this repository and Script names are the reference of the release.

## Installation

Project Page on Github: [https://github.com/erellaz/SatelliteTrailRemover](https://github.com/erellaz/SatelliteTrailRemover)

The URL to use for the PixInsight scripts automatic upload:

```
https://raw.githubusercontent.com/erellaz/SatelliteTrailRemover/refs/heads/main/updates/
```

**Note 1**: the url for PixInsight updates **must** have a trailing slash to work (if the url is copied into a forum or a web page, those editors may automatically drop the trailing slash).

**Note 2**: if you try to access the second url via a browser you get a 404 error, this is an expected behavior, the same as with all other PixInsight scripts installed or updated via url.

**Note 3**: a script that goes into Model Builder (so the script that integrates into WBPP) cannot be signed: **Signing needs a** `#feature-id` **line, while the builder explicitly forbids to have one.** So all Pipeline builder scripts will show a warning “no valid signature”. The interactive scripts, however, are signed with my developer ID.

1, 2 and 3 are well documented problems all PixInsight developers have to contend with. It is up to the PixInsight Development Team to do something about it. The alternative is to copy the scripts from the GitHub repo directly (first link), but then you lose the automatic updates functionality.

Read **[Desat_quick_start.pdf](Desat_quick_start.pdf)** (also as [.docx](Desat_quick_start.docx) and [QUICK_START.md](QUICK_START.md)). It walks you through
installing the script, testing it on a few frames, and adding it to WBPP. Its last page explains how the method works.

## How to use it

The code I distribute is 100% Javascript and works as custom scripts in PixInsight. What 99% of users will want to do 99% of the time is extremely simple:

- Open Weighted Batch Pre Processing and parametrize as usual.
- In WBPP, open the Pipeline tab and drop in either Desat_WBPP.js (or if they want both debanding and satellite removal, drop DebandDesat_WBPP.js instead). Please note you do not have to do the deband if you do not need to. Just use the right script in the pipeline builder.
- Run WBPP as usual.

Then, if the user wants a QC of the satellite removal, the companion application TrailBlink can be opened, and provided with the output folder of WBPP. TrailBlink will show side by side each image with and without the satellite trails, as well as the residuals and the satellite signal being removed.

**That’s it.**

If a user wants to change the default parameters in either Deband or Desat, just open the respective standalone script provided before launching WBPP, parametrize, and execute the standalone script on one test image; those parameters become the new default, and they persist until changed again, surviving even a restart.

![Here is WBPP with the satellite removal and debanding added via the pipeline builder](images/deband_desat.jpg)

*Here is WBPP with the satellite removal and debanding added via the pipeline builder.*

![TrailBlink to QC the result](images/satBlink.png)

*TrailBlink to QC the result.*

![Example showing how the satellite trail is removed and the data underneath is recovered](images/satBlink2.png)

*Example showing how the satellite trail is removed and the data underneath is recovered.*

## Motivation

Satellite trails on astronomical images have been a problem for many years. I started working on the problem in 2020 with some Radon Transform ([here](https://github.com/erellaz/Diffraction_Spike_removal) is the initial commit), but the solution was not robust and barely usable. Academia picked up on the idea 3 years later with some improvements ([here](https://www.universetoday.com/articles/astronomers-have-figured-out-clever-tricks-to-reduce-the-impact-of-satellite-trails)), but robustness was still lacking, as well as an easy to use tool. So I waited for somebody else to develop the solution. I waited until November 14, 2026, when I saw Starship 42 landing here, in Texas, on its catch tower. And then, it dawned on me: a solution was needed, and it was needed now. So I started the effort discussed here.

The goal of the project was a satellite trail removal solution with the following features:

- easy to implement for the user, ideally part of Weighted Batch Pre Processing (hereafter WBPP) in PixInsight or equivalent,
- easy to parametrize (and the best parametrization is to have the default just work),
- easy to QC (so a Satellite blink application opening the clean frames by default was needed),
- free to use, re-use, modify, and even free to use commercially, because it is obvious a good solution would have implications well past the amateur market,
- with a detection threshold beyond what the human eye can see,
- no false positive,
- and a removal that reveals the underlying data, when possible.

There was another problem: my Moravian C100 exhibits some slight sensor banding on underexposed images, and I had developed an efficient [Fourier deband](https://github.com/erellaz/Fourier_Deband_for_PixInsight) to take care of the problem. I wanted the deband to be deployed (optionally) alongside the satellite remover in a WBPP style workflow, because I believe both belong to the pre-stack workflow.

## Method

Having played with the problem since the 2020 Radon code mentioned above, I had come to two principles: satellite removal was a pre-stack problem, and the solution was to model the satellite trails then perform an [adaptive subtraction](https://sepwww.stanford.edu/data/media/public/sep/antoine/Research/GEO/GuittonVerschuur.pdf) of that signal from the image.

I will talk a lot about **adaptive subtraction**. If you do not have time for the paper above (you should though), here is the short of it. Adaptive subtraction removes an unwanted signal from an image by subtracting a model of that signal. The model is first adjusted to fit the image, one small window at a time. So you start with two images: your actual image, and a model of what you want to remove. The model is not exact. Brightness changes from place to place, the stars are slightly too sharp or too soft, and the position is off by a fraction of a pixel. If you subtract the model pixel to pixel, those errors spoil the result.

Instead, adaptive subtraction asks: “how much of the model, slightly blurred or shifted, best explains what I see?” It adjusts the model’s strength, shape and position through a small local matching filter, to match the image in that local window, and only then performs the subtraction. In math jargon, it sounds like this: “minimize the difference between the image and the model in the sense of an L1 or L2 norm using a matching filter kernel”. The reference peer reviewed publication is: Verschuur, D. J., Berkhout, A. J., & Wapenaar, C. P. A. (1992). *“[Adaptive surface-related multiple elimination](https://www.keeswapenaar.nl/4_Journals/Geophysics/geo_92b.pdf).”* [Geophysics](https://www.keeswapenaar.nl/4_Journals/Geophysics/geo_92b.pdf), 57(9), 1166–1177. Note the original idea should be credited to the cited authors, but I take a lot of liberty and a few shortcuts in my implementation for satellite removal; any shortcoming remains mine.

Anyways, the choice of those two guiding principles for satellite trail removal (operate pre-stack and build the satellite remover around an adaptive subtraction) are a development decision based on intuition, nothing more. They come from having observed the seismic processing industry in the last 25 years: most processes in that industry have moved from post-stack to pre-stack, each time providing a significant improvement in quality. As for the modeling then adaptive subtraction strategy, it has just become the standard in geophysics. Now, maybe somebody has better guiding principles for their own development and can provide better results? I am waiting with anticipation… but buckle up because the method proposed here works very, very well.

From here, the question was: how do I get a model of satellite trails to subtract (or adaptively subtract) from each frame? For astronomical imaging, I think the answer should be obvious: stack the data with a high rejection algorithm (Winsorized sigma stacking, rejecting at 2.5 sigma is what I use currently). Then do an adaptive subtraction of that stack from each light frame. What you get is the satellite signal plus all the random noise, which we’ll call the residuals.

Now the residuals need to be cleaned to select only the satellite trails. At that point, the Radon transform does work reliably, because the residuals are a simplified image, not crowded with stars and nebula. In fact the program does much more than just Radon, pulling many tricks available in the image and signal processing toolbox to reliably select only the satellite trails. Anyways, I was very happy to see that the Radon introduced 6 years ago found its place in the definitive solution, it felt like closing the loop at long last.

Then those satellite models, one per light frame, can be subtracted from the light frames. Because the satellite trails have already been adaptively matched, another adaptive subtraction may not be strictly necessary (I am still doing some research on that very point).

All this of course needs to happen on registered light frames, because the frames are compared to a high rejection registered stack. This has implications for the drizzled stack, which is built from calibrated rather than registered frames.

Then the light frames, registered and free of satellite trails, can be stacked (again) but this time with a low rejection algorithm, or no rejection at all, revealing the faint signal coveted by astronomers.

This works extremely well if you have enough lights to create a high rejection stack to derive your satellite model from. In case you do not have that, the model could be constructed in other ways. To be clear I have not done it (yet), so take the following paragraph as “carefree talk”. Talk is cheap while building something that actually works well is in fact difficult.

One could construct the satellite trails from ephemeris but let the adaptive subtraction match the trail(s) amplitude, width and exact position. Or construct the frame to be subtracted from each light from a catalog (eg: Gaia) using the usual tricks for building a synthetic starfield, do the adaptive subtraction to match the synthetic image to each light and remove the stars, then continue the pipeline as above. Or one could do star removal, structures removal preserving the satellites…. Many variants can thus be imagined and adapted to each use case. But for us astronomy imagers, the methodology implemented in the script just works very robustly, and (I think), should be preferred, as it does not require a catalog or ephemeris but is strictly based on the image set itself.

## Limits

The scripts do not process OSC (One Shot Color) data at this point. There is no conceptual barrier, but I do not have the data, so I have not implemented it, as I would not be able to reliably test. Doing OSC would require careful consideration, to take advantage of the crosstalk between the 3 color channels. The implementation would depend on the Bayer Matrix. Maybe somebody has the data, the time and will fork the project?

Drizzle support is implemented but consider it beta testing for now.

The trails need to be straight lines, or close to it, due to the Radon transform. However some optics have Seidel distortion (an optical aberration) and wide angle systems must have projection distortion, according to [Beltrami’s theorem](https://en.wikipedia.org/wiki/Beltrami%27s_theorem). I have not tested those limits. They should hit for a field of view wider than 90 degrees or poorly corrected optics. Enabling distortion correction at registration and preferring the use of the gnomonic projection should help, but only to a point. The implications of those 2 distortions in the drizzle workflow are yet another compounding layer I have not looked into.

There seem to be some edge effects in some cases (edge of image) if the image rotates from frame to frame. The solution is, of course, simple: the imaging system should not allow the images to rotate.

When an image has a lot of subs on one side of the Meridian, and very few subs on the other side, and the telescope has diffraction spikes, and those spikes are not aligned in the image when the meridian changes, there can be a case where those spikes can be interpreted as trails. I think I have hardened the code against this (because, I must admit it happens to my CDK), but we shall see as feedback comes. This is really an instrument problem, though.

The process is pre-stack by design, and if you stack hundreds of frames, any pre-stack process becomes hundreds of times more expensive in terms of compute than the post-stack alternative. It is worth it, though, if you look for quality, and…. it is just a compute problem. As an aside I do believe the following steps should be done pre-stack: Deband, Satellite Removal, Random Noise Attenuation, Deconvolution, Diffraction Spike Removal. At this point, I propose scripts for the first 2 of the list only.

The processes are parallelized, and each subprocess competes for memory, so the script limits the number of processes to avoid exhausting the memory. Depending on the hardware I think serious optimization is possible. Also I have not looked at GPU optimization.

I did all the testing on my CDK 14. So we shall see if the parameters are suboptimal for other systems, with a different focal length.

And of course there is the limit of not having enough frames for the winsorized stack…

## Requirements and test status

Tested with PixInsight 1.9.6 and WBPP 3.2.0 on Windows. DebandDesat_WBPP and Deband_WBPP have not yet run inside
PixInsight: they were tested in Node.js against WBPP's own pipeline code, with mocks of the PixInsight classes. The
drizzle support of Desat_WBPP 1.5 and DebandDesat_WBPP 1.1 (trails also removed from the frames drizzle reads) has
not yet run inside PixInsight either: it was tested in Node.js, with mocks and on the frames of a real WBPP run. Nor has
the removal of saturated trails of Desat 3.1 (in the WBPP builders from Desat_WBPP 1.6 and DebandDesat_WBPP 1.2): it was
tested in Node.js, on real frames with saturated trails added. Nor has the rejection of edge artifacts and diffraction
spikes of Desat 3.2, or the fast-integration guard of Desat_WBPP 1.7 and DebandDesat_WBPP 1.3: they were tested in
Node.js, the rejection on real frames.

## Files in this repository

| File | What it is |
|---|---|
| `Desat.js` | The standalone script (Script › BlackRig › Desat). Use it to test and to set the parameters. |
| `Desat.xsgn` | Code signature of the standalone script. Keep it next to the `.js` file. |
| `Deband.js` | The standalone banding removal script (Script › BlackRig › Deband): active image or a batch of files. Use it to test and to set the parameters of the deband step. |
| `Deband.xsgn` | Code signature of Deband. Keep it next to the `.js` file. |
| `README_Deband.md`, `Deband_how_it_works.docx` | Deband: overview; user guide and full description of the method. |
| `Desat_WBPP.js` | The WBPP step, selected in WBPP › Pipeline tab › Pipeline builder. It uses the parameters saved by the standalone script. Not code-signed, by design: WBPP evaluates it as text (see `README_Desat_WBPP.md`, Installation). |
| `DebandDesat_WBPP.js` | Alternative WBPP pipeline builder with two steps: banding removal (Deband 2.1) before registration, and the same trail removal step as `Desat_WBPP.js` after it. Select it instead of `Desat_WBPP.js`. Its deband parameters are those saved by `Deband.js` (without saved parameters, Deband's defaults are used). Not code-signed, by design. See `README_DebandDesat_WBPP.md`. |
| `Deband_WBPP.js` | WBPP pipeline builder with the deband step of `DebandDesat_WBPP.js` only, for banding removal without trail removal. Not code-signed, by design. See `README_DebandDesat_WBPP.md`. |
| `README_DebandDesat_WBPP.md` | DebandDesat_WBPP: what it does, settings, disk, speed and memory, checking the result, testing. |
| `Desat_quick_start.pdf` / `.docx`, `QUICK_START.md` | Quick start guide. |
| `README_Desat.md` | The standalone script: modes, usage, limitations, version history. |
| `README_Desat_WBPP.md` | The WBPP step: what it does, settings, speed and memory, reruns, limitations, verification. |
| `Desat_how_it_works.docx` | Full description of the method, with equations, figures and validation; section 13 describes other satellite models for single images (ephemeris, star catalogue). |
| `TrailBlink.js` | Optional checking tool (Script › BlackRig › TrailBlink): shows each frame before and after cleaning and records your verdicts (correct, false positive, incomplete removal, missed trail) in `trail_labels.json`. Its Deband QC mode does the same for the frames debanded by DebandDesat_WBPP. See `README_TrailBlink.md`. |
| `TrailBlink.xsgn` | Code signature of TrailBlink. Keep it next to the `.js` file. |
| `README_TrailBlink.md` | TrailBlink: modes (Review, Hunt, Deband QC), drawing, views, the labels file. |
| `AdaptiveSubtraction.js` | Adaptive subtraction of a reference image or model B from an open image A (Script › BlackRig › AdaptiveSubtraction). See `README_AdaptiveSubtraction.md`. |
| `AdaptiveSubtraction.xsgn` | Code signature of AdaptiveSubtraction. Keep it next to the `.js` file. |
| `README_AdaptiveSubtraction.md`, `AdaptiveSubtraction.png` | AdaptiveSubtraction: modes, parameters, outputs; its dialog. |
| `AdaptiveSubtraction_how_it_works.docx` | AdaptiveSubtraction: user guide and full description of the method, with use cases, equations, figures and validation. |
| `LICENSE.txt` | MIT license. |
| `CONTRIBUTING.md`, `tests/`, `tools/` | For developers: how the code is organised, the PixInsight rules it must follow, and the tests to run before submitting a change. Not needed to use the scripts. |

Use the versions together, as shipped: Desat_WBPP 1.7 or DebandDesat_WBPP 1.3 with Desat 3.2, and DebandDesat_WBPP 1.3
and Deband_WBPP 1.0 with Deband 2.1.

## Script names

The script names follow one rule: **Deband** removes banding, **Desat** removes satellite trails, **DebandDesat** does
both, and a name ending in **_WBPP** is a WBPP pipeline builder. Former names (until November 2026):
SatelliteTrailRemover → `Desat.js`, SatelliteTrailRemover_WBPP → `Desat_WBPP.js`, DebandDesat → `DebandDesat_WBPP.js`,
FourierDeband → `Deband.js`, TrailLabeler → `TrailBlink.js`. Saved parameters and WBPP caches carry
over. The reports are now `Desat_report.csv` and `Deband_report.csv`; TrailBlink also reads the old names.

## The AI controversy

This script was developed with an AI assistant. It is purely deterministic though, and I believe it is in full compliance with the PCL License and the CPD policy, as well as Juan’s explanation [here](https://pixinsight.com/forum/index.php?threads/cpd-withdrawal.27644/). I have posted the script on the PixInsight forum [here](https://pixinsight.com/forum/index.php?threads/a-pre-stack-satellite-trail-removal-for-wbpp.27703/), so it should be easy to clarify any misunderstanding or oversight on my part.

I do not want to enter the [controversy](https://pixinsight.net/dev/index.php?articles/open-letter-to-pixinsight-users-your-choice.32/), and hope I will not be dragged into it. I can testify however that compliance with complicated and changing rules is a drain on amateur programmers with no commercial aspirations.

## License

I released my code under the MIT license. I am aiming at maximum adoption, and have no problem with people reusing my code, even for commercial application, and even reusing the code for their closed source application.

## Final words

Anyways, enjoy, because it’s free, it’s open source and even better, it does work very well, at long last!

And if there is something you do not like, comment (respectfully) on one of the forums or on Github, or, better, fork and show me how it should really be done.

Or you may also just create your own better alternative, which I’d love to see and learn from.
