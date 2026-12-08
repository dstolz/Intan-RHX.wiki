# Automatic unit sorting

Instead of [drawing boxes](Sorting-Units-with-Boxes), you can let the Spike Scope sort a channel's spikes into units for you. Click **Train**, and the program collects a sample of spikes, finds the groups of similar waveforms in it, and from then on colors every new spike by the group it belongs to.

> **A monitoring aid, not spike sorting for analysis.** Automatic units help you see, during an experiment, whether a channel has one neuron or several and how each one responds. They are deliberately simple and fast. Use your usual offline spike sorting for anything you publish. Automatic units never change spike detection, audio, remote-control output, or your data files, and they aren't saved.

![Automatic units on channel A-020 of the SUBJ-ID-1170 recording](images/automatic-units.png)

*Channel A-020, SUBJ-ID-1170, 7 Dec 2026, after training with **Units** set to **Auto**. The model found two units: unit 1 (yellow) is a large spike with a trough near −220 µV and a broad positive peak, and unit 2 (green) is a smaller, more frequent spike. In the scatter plot on the right, each unit forms its own cloud. The second status line shows that two neighboring sites from the probe map, A-023 and A-019, were tried and left out because they pick up too little of these spikes. The voltage scale is set to 500 µV so that the large unit fits.*

## Training a channel

1. Start the controller (or playback). Spikes are only collected while running.
2. Open the Spike Scope (**Tools > Spike Scope**) and choose the channel. Check that its threshold is where you want it first (see [Spike detection thresholds](Spike-Detection-Thresholds)); the model is built from the spikes that threshold detects.
3. In **Automatic Units**, click **Train**.

The status line under the buttons shows progress, such as **Collecting spikes: 212 / 1500**, then **fitting 300 spikes**. Training uses up to 1,500 spikes, starting with the last 10 seconds of spikes already in memory. On a slowly firing channel it doesn't wait for all 1,500: it fits as soon as it has 300 spikes and 30 seconds of data, or 150 spikes after two minutes. If a channel has fewer than that after five minutes, training stops with **training failed: too few spikes**.

While collecting, the button reads **Cancel**. Once a model exists it reads **Retrain**. When you retrain, the old model stays in use until the new one is ready, and units that are still there keep their numbers and colors.

You can train several channels: switch the Spike Scope to the next channel and click **Train** again. Each channel has its own model.

## Reading the result

The status line then reads, for example:

**Active: 2 units, 0% unsorted (now 1%), from 300 spikes [0.15 ms/s]**

- **2 units**: how many units were found (at most four, in the usual colors: 1 yellow, 2 green, 3 cyan, 4 magenta).
- **0% unsorted**: the share of the training spikes that belonged to no unit. **(now 1%)** is the same share for recent spikes.
- **from 300 spikes**: how many spikes the model was built from.
- **[0.15 ms/s]**: how much computer time sorting uses, in milliseconds per second of data. It stays small.

Spikes that belong to no unit are drawn gray. Spikes far from every group are left unsorted rather than forced into the nearest unit.

**Show Scatter** shows the spikes as points in three dimensions, colored by unit. Each point summarizes one spike's waveform shape. Well-separated units form separate clouds. Drag to rotate the view, turn the mouse wheel to zoom, and double-click to reset it.

**Clear** removes the channel's model. If the channel has [unit boxes](Sorting-Units-with-Boxes), they are used again.

## Options

| Option | What it does |
|---|---|
| **Units** | **Auto** lets the program decide how many units there are. If it splits one neuron into two, or merges two neurons into one, choose the number yourself (1 to 4) and retrain. |
| **Ignore Threshold Clusters** | With **Units** on **Auto** and a threshold close to the noise (within about 5σ), groups of small spikes that only just cross the threshold are usually background activity, not a neuron. Check this to leave them unsorted. A channel with nothing else then has no units. |
| **Neighbors** | How many nearby probe sites to use as well (0 to 4, default 2). See [below](#using-neighboring-sites). |
| **Max Distance** | The farthest a neighboring site may be, in the units of your probe map's coordinates. **Any** means no limit. |
| **Color Rasters** | Colors the spike raster ticks in the main display by unit. See [below](#unit-colors-in-the-main-display). |
| **Show Scatter** | Shows or hides the 3-D scatter plot. |

**Units**, **Ignore Threshold Clusters**, **Neighbors** and **Max Distance** take effect at the next **Train**. All of these options are remembered on this computer; the models themselves are not.

## Using neighboring sites

On a probe, one neuron is often picked up by several sites near each other, a little differently on each. Two neurons that look alike on one site can look different on the sites around it. With **Neighbors** above zero, the model describes each spike by its waveform on the channel **and** on its nearest sites, which can separate such units.

For this to work:

1. Load your probe map: **Tools > Probe Map**, then **File > Load Probe Description File** in the Probe Map window. (See *Probe Map* in Intan's guide.)
2. The probe map must name the **same port** as the headstage you're recording on. A map written for port D finds no neighbors for a recording on port A.

Neighbors are the closest **enabled** sites on the same page of the probe map. A neighbor that doesn't actually pick up the channel's spikes (they're less than a quarter as large there) is left out automatically when the model is fitted.

The second status line shows which channels are used, for example **Channels: A-028 + A-021, A-025**, or why none were added: **no probe map loaded**, **channel is not in the probe map**, or **no enabled sites within the maximum distance**.

## When to retrain

A model is fixed once trained. If the electrode drifts or you change the threshold, the units it learned may no longer match what is being detected. The second status line then turns into a colored warning that starts **Model may be out of date** and gives the reason:

- **fewer spikes are sorted than in training**: many recent spikes fit no unit, which often means the waveforms have changed;
- **it was trained with the threshold at −55 µV** (for example): the threshold has since moved by more than a quarter;
- **the threshold polarity has changed**: the threshold switched between negative and positive.

![The out-of-date warning after the threshold was changed](images/automatic-units-out-of-date.png)

*Channel A-020 after its threshold was moved from −79 µV (when the model was trained) to −110 µV.*

When you see it, click **Retrain**.

The same line also warns when **20% or more of a channel's spikes are flagged as artifacts**. Spikes above the **Artifact Threshold** (under *Artifact Suppression* in the Spike Scope) are never sorted. If that threshold is low, the channel's biggest units can end up flagged as artifacts and left out; raise it if that happens.

## Unit colors in the main display

With **Color Rasters** checked, the spike raster ticks in the main display take the color of their unit on every channel that has a model. To see rasters, turn on the **SPK** display in the **Filter Display Selector** (see Intan's guide).

![Spike raster ticks colored by unit](images/colored-spike-rasters.png)

*SUBJ-ID-1170, 7 Dec 2026, display triggered on the Stim line. A-020 and A-042 have models; A-023 and A-041 don't. On A-020, ticks of unit 1 are yellow and ticks of unit 2 are green; A-042's model has a single unit (yellow). On A-041 the ticks keep the channel's own color. The shaded stretch is a trial, and the green vertical lines mark the stimulus turning on and off (see [Digital channel display](Digital-Channel-Display)).*

| Tick color | Meaning |
|---|---|
| Yellow, green, cyan, magenta | Spike in unit 1, 2, 3 or 4 |
| Gray | Sorted, but belongs to no unit |
| The channel's own color | Not sorted: the channel has no model, or the spike was flagged as a likely artifact, was too new to sort yet, or was skipped because the computer was busy |

A spike can only be sorted once 1.5 ms of signal after it has arrived. Normally that happens by the next screen update. At the 10, 20 and 40 ms time scales, though, the newest 1.5 ms of each sweep stays in the channel color.

A tick that holds spikes from more than one unit is split into one segment per unit. **Color Rasters** applies to all channels at once.

## Good to know

- **Not saved.** Models last until you close the program. Retrain at the start of each session.
- **Uses the ISI and PSTH tools too.** A channel with a model uses it instead of its boxes, and its units can be picked in the [ISI and PSTH tools](ISI-and-PSTH-by-Unit).
- **Steps aside when the computer is busy.** If the program's data buffer starts to fill, sorting pauses (**paused: system busy**) and resumes once the buffer has drained, so that the program keeps up with incoming data.
- **Results can vary between trainings.** With only a few hundred spikes, two trainings on the same channel can find a different number of units. A channel with broad, slow waves (for example from movement) can have them grouped as a "unit". Use **Units** to fix the number if needed.
- **Needs a sample rate of at least 10 kS/s.**
- **With neighbors, the Spike Scope keeps each spike's unit from when it arrived.** Spikes that were already in the scope when the model was trained stay gray. Click **Clear Scope** to start fresh.

---

**Next:** [ISI and PSTH by unit](ISI-and-PSTH-by-Unit)
