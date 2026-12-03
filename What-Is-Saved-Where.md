# What is saved where

The new settings are kept in three different places. This matters when you move between rigs, share a settings file, or restart the program in the middle of an experiment.

## In your settings file

Saved by **File > Save Settings** and restored by loading the file, on any computer:

| Setting | Page |
|---|---|
| Spike detection thresholds, including those set by Auto Threshold or applied to all channels | [Spike detection thresholds](Spike-Detection-Thresholds) |
| Audio **Mode** (Waveform or Spike Tones), Spike Tones channels, tone length and pitch range | [Spike Tones audio](Spike-Tones-Audio) |
| For each digital line: **Plot Style**, **Invert**, **Overlay Markers**, **Shade Active** | [Digital channel display](Digital-Channel-Display) |

## On this computer

Remembered for your Windows account on this computer, across restarts. They are not in settings files, so another rig keeps its own choices:

| Setting | Page |
|---|---|
| The **Recent Settings** list (one list per controller type) | [Settings files](Settings-Files-and-Starting-a-Session#recent-settings) |
| **Rescan Ports Before Loading** and **Start Recording After Loading** | [Settings files](Settings-Files-and-Starting-a-Session#rescan-ports-before-loading) |
| Auto Threshold's **Apply To**, **Multiplier k**, **Negative**, **Noise Window** and **Update Every** (but not whether it is on) | [Spike detection thresholds](Spike-Detection-Thresholds#automatic-thresholds) |
| Automatic Units' **Units**, **Ignore Threshold Clusters**, **Neighbors**, **Max Distance**, **Color Rasters** and **Show Scatter** | [Automatic unit sorting](Automatic-Unit-Sorting#options) |

## Only until you close the program

| What | Page |
|---|---|
| Unit boxes | [Sorting units with boxes](Sorting-Units-with-Boxes) |
| Automatic unit models | [Automatic unit sorting](Automatic-Unit-Sorting) |
| Whether Auto Threshold is on (it always starts off) | [Spike detection thresholds](Spike-Detection-Thresholds) |
| Settings kept for a headstage that wasn't connected when you loaded a settings file (also cleared when you load another settings file) | [Settings files](Settings-Files-and-Starting-a-Session#loading-a-settings-file-when-a-headstage-isnt-connected) |

## In your data files

Nothing new. Recordings made with this version are in Intan's normal formats and carry Intan's version number (3.5.2), so Intan's own MATLAB and Python readers, and any other software that reads Intan files, open them as usual. Unit labels from boxes or automatic sorting are never written to data files, and they are never sent to remote-control software.
