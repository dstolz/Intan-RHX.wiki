# Version history

The lab version number is shown in the title bar. All versions are based on Intan RHX **3.5.2**, and that is the version written into data and settings files. Intan's own release notes are in `intan_rhx_release_notes.txt` in the repository.

**Minor** numbers (2.**1**.0, 2.**2**.0, ...) go up for new features or changed behavior. **Patch** numbers (2.4.**1**, ...) go up for fixes and cosmetic changes.

## 2.4.0 (3 December 2026)

- Automatic units can use **neighboring probe sites** from the probe map, with **Neighbors** and **Max Distance** options. → [Automatic unit sorting](Automatic-Unit-Sorting#using-neighboring-sites)
- **"Model may be out of date"** warning when fewer spikes are sorted than in training, or the threshold has changed since training. → [When to retrain](Automatic-Unit-Sorting#when-to-retrain)
- The Spike Scope notes when 20% or more of a channel's spikes are flagged as artifacts and therefore not sorted.
- The status line also shows the share of recent spikes left unsorted.

## 2.3.0 (3 December 2026)

- Spike raster ticks in the main display are **colored by automatic unit**, with a **Color Rasters** option. → [Unit colors in the main display](Automatic-Unit-Sorting#unit-colors-in-the-main-display)

## 2.2.0 (2 December 2026)

- **Automatic unit sorting** in the Spike Scope, with a 3-D scatter plot. Automatic units can also be chosen in the ISI and PSTH tools. → [Automatic unit sorting](Automatic-Unit-Sorting)

## 2.1.0 (2 December 2026)

- **Digital channel display**: Block style, Invert, onset/offset markers and shading across all plots. → [Digital channel display](Digital-Channel-Display)

## 2.0.0 (2 December 2026)

- The lab version number is shown in the title bar.

This first numbered version also includes everything added from 20 November to 2 December 2026:

- **Recent Settings** in the File menu, with **Rescan Ports Before Loading** and **Start Recording After Loading**. → [Settings files](Settings-Files-and-Starting-a-Session)
- Settings files load even when a headstage isn't connected; the settings for its channels are applied after a port rescan. Shorter, clearer settings warnings. → [Settings files](Settings-Files-and-Starting-a-Session#loading-a-settings-file-when-a-headstage-isnt-connected)
- A settings file from another software version shows a notice in the status bar instead of a pop-up.
- **File > Save Settings** works while running.
- **Auto Threshold** (k·σ) in the Spike Scope, and manual thresholds applied to all enabled channels. → [Spike detection thresholds](Spike-Detection-Thresholds)
- **Unit boxes** in the Spike Scope, for up to four units per channel. → [Sorting units with boxes](Sorting-Units-with-Boxes)
- **Unit** selection in the ISI and PSTH tools; likely artifacts are no longer counted. → [ISI and PSTH by unit](ISI-and-PSTH-by-Unit)
- **Spike Tones** audio mode. → [Spike Tones audio](Spike-Tones-Audio)
- Fixed: the tallest ISI and PSTH histogram bars could be cut off at the top of the plot.
- Fixed: remote-control commands that load or save settings files now keep the upper and lower case of file names. → [Remote control commands](Remote-Control-Commands)
