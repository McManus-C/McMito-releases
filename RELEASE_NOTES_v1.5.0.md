# MCMITO 1.5.0 — 14 November 2026

MCMITO 1.5.0 handles protocols whose occlusions are not all the same length, such as the high- and low-oxygen-availability protocol of Pilotto et al. (2022). Each occlusion can now have its own duration, set from a schedule or marked on the trace. A crop can be undone, and text in dark mode is readable again. With the default *Constant* timing, every result is identical to 1.4.3. Sessions and preferences from earlier versions open unchanged, and updating keeps your licence key and settings.

**Download:** `MCMITO_Setup_1.5.0.exe` from the *Assets* list below (the `manifest.txt` file is used by the in-app updater; you do not need it).
**Already on 1.1.0 or later?** Use *Settings → About → Check for updates* and the app installs 1.5.0 for you.

---

## New

- **Occlusion timing** (Data Cleaning sidebar, under the file box). Choose one of three modes:
  - **Constant.** Every occlusion has the same duration and cycle period, as in earlier versions. Every existing file opens in this mode.
  - **Varying.** Set durations and cycle periods for ranges of occlusions before auto-detect, for all sets or per set. For example, occlusions 1–10 at 3 s and 11–15 at 5 s. Auto-detect follows the schedule.
  - **Manual.** Mark where each occlusion ends on the trace, for protocols whose occlusions are timed to a target. *Pre-fill missing ends* places each end at the nominal duration, ready to drag. *Release* snaps an end to the O2Hb minimum. An end must lie between its onset and the next onset.

  In *Varying* and *Manual* timing:
  - the traces shade each occlusion from onset to end;
  - blood flow correction Method 1 uses each occlusion's own window;
  - the Excel slope sheet adds `OcclusionEnd_s`, `OcclusionDuration_s`, `DurationSource` and `SlopeSpan`, and the Metadata sheet and the PDF methods record the timing mode.
- **Slope span** (Mitochondrial Oxidative Capacity tab, *Varying* and *Manual* timing). Choose *Each occlusion's full duration*, or *Fixed length from onset* for every occlusion. An occlusion shorter than the fixed span is excluded, with the reason in its notes. The slope window mode and trims apply inside the span. The recovery fit still times each occlusion from its onset.
- **Reversible crop.** The full recording is kept behind a crop. Crop again to widen the window, or click *Restore full recording* to undo it: markers outside the window come back, and edits you made after cropping are kept. A session saved after cropping keeps the full recording, so *Restore* also works after you reopen it. Files cropped in 1.4.3 or earlier hold only the cropped data.

## Fix

- **Dark mode: text in drop-down lists and other inputs is readable.** Since the page framework's last update, the drop-down boxes stayed white while their text turned pale, for example in the channel-mapping dialog. The dark theme now colours them correctly.

## Results that change: McMito Live recordings

McMito Live recordings now open in the timing they were recorded with:

- If the occlusions were released at a desaturation target, the recording opens in **Manual** timing, with an end at each cuff release that McMito Live recorded.
- If the protocol had occlusions of different planned lengths, it opens in **Varying** timing, with that protocol's schedule.

Earlier versions analysed such recordings with a single median duration for every occlusion. For example, a session whose set A used 5 s occlusions and set B 6 s was analysed with 5.5 s windows for both. Slopes and *k* for these recordings will therefore differ from an analysis made with 1.4.3 or earlier. **If you have reported results from target-released or mixed-length McMito Live sessions, please re-run them in 1.5.0.** Recordings with one fixed occlusion length, and every OxySoft and Train.Red app file, give the same results as before. A timing mode you choose and save in 1.5.0 is kept.

## Compatibility

- Algorithm version 2. With *Constant* timing every result is identical to 1.4.3. This was checked cell for cell on the 10-participant validation cohort, a 720-recording in-silico sweep and 160 auto-detect runs. In silico, the new modes recover the true time constant within 0.7 %.
- Windows 10 / 11. Updating keeps your licence key, its expiry and all preferences.
- A file saved in 1.5.0 still opens in 1.4.3, which ignores the occlusion ends and analyses with the single duration.

## Citation

McManus, C. (2026). *MCMITO: Near-infrared spectroscopy analysis of skeletal-muscle mitochondrial oxidative capacity* (Version 1.5.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.21976705

Please also cite the method: Ryan TE, Erickson ML, Brizendine JT, Young HJ, McCully KK. Noninvasive evaluation of skeletal muscle mitochondrial capacity with near-infrared spectroscopy: correcting for blood volume changes. *J Appl Physiol* 2012;113(2):175–183. If you use Method 4 or the best-fit window, also cite Beever AT, Tripp TR, Zhang J, MacInnis MJ. NIRS-derived skeletal muscle oxidative capacity is correlated with aerobic fitness and independent of sex. *J Appl Physiol* 2020;129(3):558–568.

MCMITO is for research and educational use only and is not a medical device.
