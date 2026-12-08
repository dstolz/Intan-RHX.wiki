# Digital channel display

The controller's digital inputs and outputs often carry the events of an experiment: trial start and end, stimulus on, a lick, a reward. In Intan's program they are drawn as thin lines that step up and down. This version can draw them as solid blocks, and can mark their on and off times across all the waveforms, so you can see at a glance how the neural signals line up with the experiment.

![Digital lines as blocks, with the InTrial line shading all plots and Stim onset and offset markers](images/digital-blocks-and-overlays.png)

*SUBJ-ID-1170, 7 Dec 2026, display triggered on the Stim line. All six behavior lines are drawn as blocks. **InTrial** (yellow) shades every plot while a trial is running. **Stim** (green) draws a vertical marker across every plot when it turns on (at about 250 ms) and off (at about 750 ms). The trial was still running for the whole sweep, so every plot is shaded.*

## Setting it up

Open the **Digital** tab of the control panel (second row of tabs). **Display > Digital Channel Display** also takes you there. The tab lists every digital input and output on the controller, with its name and color.

![The Digital tab of the control panel](images/digital-tab.png)

*Set up as for the picture at the top of this page: lines 1 to 6 as blocks, onset and offset markers on Stim (DIGITAL-IN-03), and shading on InTrial (DIGITAL-IN-04).*

For each line you can set:

| Column | Choices | What it does |
|---|---|---|
| **Style** | **Line** or **Block** | **Line** is Intan's original step plot. **Block** fills the trace with a solid bar while the line is active, and draws a faint line through the middle of the trace the rest of the time. **All Line** and **All Block** set every line at once. |
| **Invert** | on or off | For lines that are active when **low**. Blocks, markers and shading then follow the low state. A Line-style trace still shows the real levels. An inverted line's name gets a **~** in front of it in the display. |
| **Markers** | **None**, **Onset**, **Offset**, **Both** | Draws a vertical line, in the digital line's color, across **every** plot in every column each time the line turns on, off, or both. |
| **Shade** | on or off | Tints **every** plot in the line's color while the line is active. |

Each change shows up in the display straight away. There is nothing to apply or close, and you can make changes while the controller is running or recording.

> **Earlier versions** (2.1 to 2.4) had these options in a separate **Digital Channel Display** window with **Apply** and **OK** buttons. The options and what they do are the same.

## Things to know

- **A line doesn't need to be on screen** to draw markers or shading. You can hide or disable a digital channel and still have it mark events on the neural channels.
- Changes are found sample by sample, so even a pulse too short to show up as a step on screen still gets its marker.
- These options **only change the display**. Recorded data are not affected.
- They are **saved in your settings file**, per digital channel. Older versions of the program ignore them, so the same settings file still loads there.

> **Tip:** to line up every sweep on an event, use the display trigger (the **Trigger** tab of the control panel; see Intan's guide) on the same digital line. The picture at the top of this page was made by triggering on the rising edge of **Stim**, positioned at 1/4 of the sweep.

---

**Next:** [What is saved where](What-Is-Saved-Where)
