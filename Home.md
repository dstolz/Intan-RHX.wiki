# Intan RHX: lab version

This wiki covers **the lab's version of the Intan RHX software**. It is Intan's program with a set of added features for running experiments: faster session setup, automatic spike thresholds, sorting spikes into units while you record, spike-tone audio, a common reference, and clearer digital channel displays.

> ## 📘 Start with Intan's user guide
>
> **[Download the Intan RHX User Guide from Intan's Software downloads page →](https://www.intantech.com/downloads.html?tabSelect=Software&yPos=0)**
>
> Everything Intan's program does also works the same way in this version: connecting a controller, the main display, filters, impedance testing, recording, file formats, triggered recording, stimulation, the Spike Scope, ISI and PSTH tools, and remote control. **This wiki doesn't repeat any of that.** It only describes what is new or different here, and it points to the relevant section of Intan's guide where that helps.

![The main window playing back the SUBJ-ID-1170 recording from 7 December 2026](images/main-window-overview.png)
*The main window playing back the SUBJ-ID-1170 recording from 7 December 2026. The behavior lines at the top are drawn as solid blocks. The trial line shades every plot while a trial runs, and green markers show when the stimulus turned on and off. The display is triggered on the stimulus line, so the stimulus starts about 250 ms into the sweep. The control panel is open on the **Digital** tab, where these display options are set.*

## Which version am I running?

The version number is at the end of the program name in the title bar. This wiki describes **v2.6.0**.

![Title bar showing the lab version number](images/title-bar-version.png)

This number belongs to the lab version. Intan's own version number, **3.5.2**, is still shown in **Help > About** and is still written into data and settings files. So your recordings stay readable by Intan's MATLAB and Python file readers, and by any other software that reads Intan files.

If your title bar shows a lower number, some features on these pages will be missing. Ask whoever maintains the rig computers to update it.

## What's new in this version

| Feature | What it does for you | Page |
|---|---|---|
| **Recent Settings** | Load one of your last nine settings files from the File menu or the **Recent** tab. Optionally rescan the headstage ports first, and start recording as soon as the file loads. | [Settings files and starting a session](Settings-Files-and-Starting-a-Session) |
| **Settings files with a headstage missing** | A settings file still loads when a headstage is unplugged. Its settings for that headstage are applied when the headstage is connected and the ports are rescanned. The warning message is shorter and easier to read. | [Settings files and starting a session](Settings-Files-and-Starting-a-Session#loading-a-settings-file-when-a-headstage-isnt-connected) |
| **Save settings while recording** | **File > Save Settings** now works while the controller is running or recording. | [Settings files and starting a session](Settings-Files-and-Starting-a-Session#saving-settings-while-running) |
| **Automatic thresholds** | Sets each channel's spike detection threshold from its own noise level, and keeps it updated while you record. | [Spike detection thresholds](Spike-Detection-Thresholds) |
| **One threshold for all channels** | Type or click a threshold once and apply it to every enabled channel. | [Spike detection thresholds](Spike-Detection-Thresholds#setting-one-threshold-on-every-channel) |
| **Unit boxes** | Draw boxes on the Spike Scope to separate up to four units on a channel by waveform shape. | [Sorting units with boxes](Sorting-Units-with-Boxes) |
| **Automatic units** | Click **Train** and the Spike Scope sorts a channel's spikes into units for you. It can also use the neighboring sites on your probe. | [Automatic unit sorting](Automatic-Unit-Sorting) |
| **Colored spike rasters** | Spike ticks in the main display take the color of their unit. | [Automatic unit sorting](Automatic-Unit-Sorting#unit-colors-in-the-main-display) |
| **ISI and PSTH by unit** | Show the ISI histogram or PSTH for one unit instead of all the spikes on a channel. | [ISI and PSTH by unit](ISI-and-PSTH-by-Unit) |
| **Spike Tones audio** | Hear a short tone for every spike, with a different pitch for each channel, so you can listen to many channels at once. | [Spike Tones audio](Spike-Tones-Audio) |
| **Common reference** | Subtract the average or median of the enabled channels to remove noise they share: in the display only, or in the recorded data too. | [Common reference](Common-Reference) |
| **Digital channel display** | Draw digital inputs as solid blocks, invert them, and mark their on/off times across all the waveforms, from the **Digital** tab. | [Digital channel display](Digital-Channel-Display) |

Smaller changes and fixes are listed on [Version history](Version-History).

## What these features don't change

Most of the new tools only change **what you see and hear**. They don't change what is recorded.

- **Display and listening only:** unit boxes, automatic units, colored rasters, ISI and PSTH unit selection, Spike Tones audio, the digital channel display, and the common reference with only **Show in waveform display** on. Your data files are identical with these tools on or off.
- **These change real settings:** automatic thresholds, and a manual threshold applied to all channels, set each channel's actual spike detection threshold. These thresholds go into a recording's spike events when you save them, and into the spike data sent to remote-control software, just as thresholds you type by hand do.
- **This changes the recorded data:** the common reference with **Apply to saved data** on. The saved waveforms and spikes are referenced, and the unreferenced signals are not kept. See [Common reference](Common-Reference).
- **This starts a recording:** **Start Recording After Loading** starts recording for you, the same as clicking **Record**.

[What is saved where](What-Is-Saved-Where) lists which of the new settings go into your settings file, which are remembered on the computer, and which last only until you close the program.

## Pages

1. [Settings files and starting a session](Settings-Files-and-Starting-a-Session)
2. [Spike detection thresholds](Spike-Detection-Thresholds)
3. [Sorting units with boxes](Sorting-Units-with-Boxes)
4. [Automatic unit sorting](Automatic-Unit-Sorting)
5. [ISI and PSTH by unit](ISI-and-PSTH-by-Unit)
6. [Spike Tones audio](Spike-Tones-Audio)
7. [Common reference](Common-Reference)
8. [Digital channel display](Digital-Channel-Display)
9. [What is saved where](What-Is-Saved-Where)
10. [Remote control commands](Remote-Control-Commands): for people who write experiment scripts
11. [Version history](Version-History)

The screenshots of recordings in this wiki come from playing back the SUBJ-ID-1170 session recorded on 7 December 2026 (a 64-channel headstage on port A, 25 kHz) in **Data File Playback** mode.
