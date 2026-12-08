# ISI and PSTH by unit

The **ISI** (inter-spike interval histogram) and **PSTH** (peri-stimulus time histogram) tools are described in Intan's user guide under *Analysis Tools*. In this version, both have a **Unit** dropdown, so you can look at one neuron at a time instead of every spike on the channel.

| Unit choice | Spikes included |
|---|---|
| **All Spikes** | Every spike on the channel (as in Intan's version, except likely artifacts; see below) |
| **Unit 1** to **Unit 4** | Only that unit's spikes |
| **Unsorted** | Only spikes that belong to no unit |

Units come from the Spike Scope, either from [unit boxes](Sorting-Units-with-Boxes) or from an [automatic unit model](Automatic-Unit-Sorting). Each unit is shown with its color swatch in the dropdown, and the histogram is drawn in that color.

![ISI histogram of unit 2 on channel A-020](images/isi-by-unit.png)

*ISI histogram for unit 2 (green) on channel A-020, SUBJ-ID-1170, 7 Dec 2026, sorted by an automatic model: 1,421 intervals from the whole 3-minute session, an average rate of 7.7 spikes per second. Intervals of 10–30 ms are the most common, with a long tail of longer ones.*

![PSTH of unit 2 on channel A-020, triggered on the Stim line](images/psth-by-unit.png)

*PSTH for the same unit, triggered on the rising edge of the Stim line (DIGITAL-IN-03), from all 10 trials of the session in 20 ms bins. Raster dots and histogram bars are drawn in the unit's color.*

## How it behaves

- **Switching units doesn't lose data.** The tools keep counting all units in the background, so you can flip between **All Spikes**, each unit, and **Unsorted** without starting over.
- **Changing the units starts that channel over.** Editing a channel's boxes (finishing a drag, deleting a box, **Clear Unit**, **Clear All**) clears the ISI and PSTH for that channel, so a histogram never mixes spikes sorted in two different ways.
- **Likely artifacts are left out.** Spikes that the Spike Scope flags as likely artifacts (above its **Artifact Threshold**) are no longer counted, even under **All Spikes**. This is a change from Intan's version.

## Saved data

When you click **Save Data**, the files say which spikes they contain:

- The plot title, and therefore the PNG screen capture, includes the unit, for example **A-020 - Unit 2**.
- MATLAB (.mat) files contain an extra text field, `unit`, such as `'Unit 2'` or `'All Spikes'`.
- In CSV files, the column headers end with the unit in parentheses.
- In the PSTH's MATLAB file, the trial raster still holds 0s and 1s, now for the selected unit only.

## Also fixed

In Intan's version, the tallest bars of the ISI and PSTH histograms were sometimes cut off at the top of the plot, because the y axis was scaled slightly too short for some values. The axis now always reaches above the tallest bar. Only the display changed; histogram values and saved data are the same.

---

**Next:** [Spike Tones audio](Spike-Tones-Audio)
