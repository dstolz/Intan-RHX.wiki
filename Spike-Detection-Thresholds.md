# Spike detection thresholds

Each amplifier channel has a spike detection threshold. When the filtered signal crosses it, the program counts a spike: a snippet appears in the Spike Scope, a tick appears in the spike raster, and the spike is used by the ISI and PSTH tools. Intan's user guide covers thresholds and the Spike Scope (see *Spike Scope* and *Set Spike Detection Thresholds*). This version adds two ways to set thresholds on many channels quickly.

All the controls are in the Spike Scope (**Tools > Spike Scope**), under **Spike Detection Settings**.

![Spike Scope with Auto Threshold on: SUBJ-ID-1170, 7 Dec 2026, channel A-028](images/spike-scope-auto-threshold.png)

*Auto Threshold on channel A-028 of the SUBJ-ID-1170 recording. The noise level σ is about 13 µV, so with k = 5 the threshold is set to −64 µV. The **Detection Threshold** box is greyed out because Auto Threshold is controlling it.*

---

## Automatic thresholds

Turn on **Auto Threshold (k·σ)**, and while the controller runs, the program sets each channel's threshold to a multiple of that channel's own background noise, and keeps it updated.

- **σ (sigma)** is the channel's background noise level. It is worked out from the median of the filtered signal, so a channel that fires a lot doesn't push its own threshold up the way it would with RMS. While Auto Threshold is on, σ is shown at the top of the scope next to RMS (*RMS: 16 µV σ: 12 µV* above).
- **Multiplier k** sets how many times σ the threshold is (from 1 to 20). Larger values catch fewer, bigger spikes; smaller values catch more spikes and more noise. Values of 4 to 5 are common.
- **Negative**: when checked, the threshold is below zero (−k·σ), which suits most extracellular spikes. Uncheck it for a positive threshold.
- **Noise Window** is how many seconds of recent signal are used to measure σ (0.5 to 10 s). A longer window gives a steadier estimate.
- **Update Every** is how often the thresholds are recalculated (0.5 to 10 s).
- **Apply To** chooses **This Channel** (only the channel shown in the Spike Scope) or **All Enabled Channels**. With all channels, each channel still gets its own threshold from its own σ.

The line under these controls reports what happened at the last update, for example **Auto: 64 channels, 50.2 ms**: the number of channels updated and how long the calculation took. **Auto: starts when running** means the controller is stopped; **Auto: waiting for data** means it hasn't yet collected a full noise window.

Things to know:

- **Auto Threshold is always off when the program starts**, so thresholds never change unless you ask. Your k, window, update and Apply To choices are remembered on this computer.
- It **keeps working when you close the Spike Scope window**. To stop it, reopen the Spike Scope and uncheck the box.
- While it is on, you can't type a threshold or click the scope to set one; the threshold box is greyed out. With **All Enabled Channels**, **Channels > Set Spike Detection Thresholds** is unavailable too, because Auto Threshold would immediately overwrite whatever it set.
- **These are real thresholds.** They decide which spikes are detected, so they affect the spike rasters, the ISI and PSTH tools, Spike Tones audio, spike data sent to remote-control software, and spike events saved with a recording. They are saved in your settings file like any threshold you type in.

## Setting one threshold on every channel

With Auto Threshold **off** and **Apply To** set to **All Enabled Channels**, a threshold you set by hand goes to **every enabled amplifier channel**, not just the one in the scope. This works however you set it: typing in **Detection Threshold**, clicking in the scope, or holding Ctrl and turning the mouse wheel over the scope.

The status line confirms it, for example **Manual: set on 64 channels**. A typed number is applied when you press Enter or click elsewhere, so the partial values you type on the way (the "−7" of "−70") don't reach the channels.

> **Careful:** this replaces every channel's individual threshold. To change only the channel in the scope, set **Apply To** back to **This Channel** first.

---

**Next:** [Sorting units with boxes](Sorting-Units-with-Boxes)
