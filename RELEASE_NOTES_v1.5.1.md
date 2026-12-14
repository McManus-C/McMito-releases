# MCMITO 1.5.1 — 14 December 2026

MCMITO 1.5.1 is a maintenance release with one fix: more Artinis OxySoft exports now open. Some exports give the channel names as column headers above the data instead of in a separate legend, and MCMITO 1.5.0 stopped these with "file structure not recognised". MCMITO now reads the channel names from the header row. Files with a legend import exactly as before. The analysis engine is unchanged (algorithm version 2). Sessions and preferences from earlier versions open unchanged, and updating keeps your licence key and settings.

**Download:** `MCMITO_Setup_1.5.1.exe` from the *Assets* list below (the `manifest.txt` file is used by the in-app updater; you do not need it).
**Already on 1.1.0 or later?** Use *Settings → About → Check for updates* and the app installs 1.5.1 for you.

---

## Fix

- **OxySoft exports without a legend now import.** When an export has no `Legend:` block and lists the channel names as a column-header row under `Data:`, MCMITO builds the channel list from that row. The mapping dialog says so; please check that the selected channels are the ones you want. This path is used only for files that identify themselves as OxySoft exports and include a `(Sample number)` column, so other tables are not imported with a wrong time axis.
- **Clearer message when a file cannot be read.** The "file structure not recognised" message now says what MCMITO looked for. If an OxySoft export still does not open, please email it to cmcman@essex.ac.uk.

## Compatibility

- Algorithm version 2 (unchanged). Results are identical to 1.5.0. OxySoft files with a legend take the same import path as before; nine legacy exports were re-imported and gave identical data.
- Windows 10 / 11. Updating keeps your licence key, its expiry and all preferences.
- McMito Live stays at 1.5.0 for now; its built-in analysis picks up this fix in its next release.

## Citation

McManus, C. (2026). *MCMITO: Near-infrared spectroscopy analysis of skeletal-muscle mitochondrial oxidative capacity* (Version 1.5.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.21976705

Please also cite the method: Ryan TE, Erickson ML, Brizendine JT, Young HJ, McCully KK. Noninvasive evaluation of skeletal muscle mitochondrial capacity with near-infrared spectroscopy: correcting for blood volume changes. *J Appl Physiol* 2012;113(2):175–183. If you use Method 4 or the best-fit window, also cite Beever AT, Tripp TR, Zhang J, MacInnis MJ. NIRS-derived skeletal muscle oxidative capacity is correlated with aerobic fitness and independent of sex. *J Appl Physiol* 2020;129(3):558–568.

MCMITO is for research and educational use only and is not a medical device.
