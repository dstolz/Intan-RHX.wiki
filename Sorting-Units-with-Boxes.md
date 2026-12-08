# Sorting units with boxes

A channel often picks up more than one neuron. The Spike Scope's **Unit Discriminator** lets you separate up to **four units** on a channel by drawing boxes that a unit's spikes pass through. You can then watch each unit in its own color, and look at one unit at a time in the [ISI and PSTH tools](ISI-and-PSTH-by-Unit).

This is a viewing aid while you record. It doesn't change spike detection, audio, remote-control output, or anything in your data files.

![Unit boxes on channel A-028 of the SUBJ-ID-1170 recording](images/spike-scope-unit-boxes.png)

*Channel A-028, SUBJ-ID-1170, 7 Dec 2026. Unit 1 (yellow) has two boxes, one on the deepest part of the trough and one on the positive peak, so it takes the larger spikes. Unit 2 (green) has two boxes just above and below those, on a shallower trough (mostly hidden under the traces) and a lower peak, so it takes the smaller spikes. Spikes that fit neither are drawn in dim gray. The counts above the traces (U1: 28, U2: 20, Unsorted: 2) are for the spikes currently shown. Splitting spikes by size like this is a judgment call: the [automatic sorter](Automatic-Unit-Sorting) finds a single unit on this channel.*

## How a spike is assigned

- A spike belongs to a unit if its waveform passes through **every** box of that unit.
- If it fits more than one unit, the **lowest-numbered** unit wins. So give unit 1 the most specific boxes.
- A spike that fits no unit is **unsorted** and drawn in dim gray.

The unit colors are the same everywhere in the program: **1 yellow, 2 green, 3 cyan, 4 magenta**.

## Drawing boxes

1. Open the Spike Scope (**Tools > Spike Scope**) and pick the channel.
2. Check **Draw Boxes**. While it is checked, clicking the scope edits boxes instead of setting the threshold.
3. Click a **Unit** button (**1** to **4**) to choose which unit the next box belongs to.
4. Drag in the scope to draw a box. Draw boxes over the parts of the waveform that make that unit different, for example the depth of its trough, or a peak at a particular time.

To change boxes while **Draw Boxes** is checked:

| To... | Do this |
|---|---|
| Move a box | Drag the box |
| Resize a box | Drag one of its edges or corners |
| Delete a box | Right-click it |
| Cancel a drag in progress | Press Esc |
| Delete all boxes of the selected unit | **Clear Unit** |
| Delete all boxes on this channel | **Clear All** |

Uncheck **Draw Boxes** when you're done, so that clicking the scope sets the threshold again.

**Show Unsorted** hides or shows the gray unsorted spikes. Hiding them makes the units easier to see on a busy channel.

## Things to know

- **Boxes are kept for each channel separately.** Switching the Spike Scope to another channel and back keeps them, and so does closing and reopening the Spike Scope.
- **Boxes are not saved.** They last until you close the program, and they aren't stored in settings files.
- Editing a channel's boxes **restarts the ISI and PSTH tools for that channel**, so their histograms never mix spikes sorted with old and new boxes.
- If a channel also has an [automatic unit model](Automatic-Unit-Sorting), the model is used instead of the boxes. The boxes are then drawn dim and dotted, and they come back into use if you **Clear** the model.

---

**Next:** [Automatic unit sorting](Automatic-Unit-Sorting)
