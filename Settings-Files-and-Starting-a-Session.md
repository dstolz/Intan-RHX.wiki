# Settings files and starting a session

A settings file holds nearly every choice you make in the program: channel names and colors, which channels are enabled, filters, thresholds, display layout, and the recording file name and folder. Intan's user guide explains what a settings file contains and how **File > Load Settings** and **File > Save Settings** work. This page covers what the lab version adds:

- [Recent Settings](#recent-settings): reload a settings file in two clicks
- [The Recent tab](#the-recent-tab): the same list, always in view on the control panel
- [Rescan Ports Before Loading](#rescan-ports-before-loading)
- [Start Recording After Loading](#start-recording-after-loading)
- [Loading a settings file when a headstage isn't connected](#loading-a-settings-file-when-a-headstage-isnt-connected)
- [Version notice in the status bar](#version-notice-in-the-status-bar)
- [Saving settings while running](#saving-settings-while-running)

---

## Recent Settings

**File > Recent Settings** lists the last nine settings files you loaded or saved, newest first. (Versions before 2.5 kept ten.)

![File > Recent Settings, with Rescan Ports Before Loading and Start Recording After Loading turned on](images/recent-settings-menu.png)

- Click a file to load it. The files are numbered, so with the menu open you can also press **1** to **9**.
- The list is kept separately for each type of Intan controller, because a settings file only loads on the type of controller it was saved with. A rig with a USB Interface Board and a rig with a Recording Controller each show their own list.
- If a file has been moved or deleted since you last used it, a message tells you so, and the file is removed from the list.
- **Clear Recent Settings** empties the list. It doesn't delete any files.
- The menu is unavailable while the controller is running. Stop first, then load.

> **Tip: one settings file per animal.** A settings file also stores the recording file name and folder. If you keep one settings file per animal (for example `SUBJ-ID-1171_Intan_64ch_Rig3.xml`), choosing it from Recent Settings sets up the channels *and* the file name in one step. In the **Select File** dialog (see Intan's guide), turn on **Create new save directory with timestamp for each recording** so that each session gets its own folder.

## The Recent tab

The **Recent** tab of the control panel (second row of tabs) shows the same list without opening a menu, so it is always one click away between sessions.

![The Recent tab of the control panel](images/recent-tab.png)

1. Click a file to select it. Its full folder path appears under the list. If two files have the same name, the list also shows which folder each is in.
2. Click **Load Selected Settings**.

**Rescan Ports Before Loading** and **Start Recording After Loading** are the same two options as in the File menu: checking one here also checks it there. Loading from this tab works exactly like choosing the file from **File > Recent Settings**, including the checks before a recording is started.

The tab is grayed out while the controller is running.

## Rescan Ports Before Loading

When **Rescan Ports Before Loading** is checked (at the bottom of the Recent Settings menu, or on the [Recent tab](#the-recent-tab)), choosing a recent settings file first rescans the headstage ports, exactly as if you had clicked **Rescan Ports** on the **Config** tab. The settings are then applied to the headstages that are actually plugged in at that moment.

Use this when you plug in the headstage after starting the program, or when you switch between rigs or headstages. The option stays on or off until you change it, and it only affects files loaded from **Recent Settings** or the **Recent** tab.

## Start Recording After Loading

**Start Recording After Loading** turns the Recent Settings menu into a one-step "set up and record" button: choose a file, and the program rescans the ports, loads the file, and starts recording, the same as clicking **Record**.

This option can only be turned on while **Rescan Ports Before Loading** is also on.

Recording starts **only if everything checks out**:

- the settings file loaded,
- at least one headstage was found when the ports were rescanned,
- every channel in the settings file was found (no headstage missing),
- the file loaded without warnings (a [version notice](#version-notice-in-the-status-bar) is fine), and
- the settings file sets a valid recording file name.

If any of these fails, recording does **not** start, and a **Recording Not Started** message says why, for example *"...because no headstages were detected when the ports were rescanned."* So a recording is never silently skipped, and never started on the wrong set of channels.

> **Note:** Only **File > Recent Settings** and the **Recent** tab can start a recording. **File > Load Settings** never starts one, whatever these options are set to.

## Loading a settings file when a headstage isn't connected

In Intan's program, a settings file doesn't load at all if it mentions channels the controller can't see, for example because one headstage is unplugged. In this version:

1. Everything the controller *can* use is loaded.
2. The settings for channels it can't see right now (for example, a headstage that isn't plugged in yet) are **kept in reserve**.
3. When you plug the headstage in and rescan the ports (**Rescan Ports** on the **Config** tab), the kept settings are applied to the new channels automatically, together with the file's display layout. The result is the same as if the headstage had been connected when you loaded the file.

The kept settings are discarded when you load another settings file.

A shorter warning tells you what happened. Long channel lists are collapsed into ranges, such as **B-000 – B-063**:

![Settings File Warning listing channels on port B that were not found](images/settings-file-warning.png)

*Here a settings file for two headstages (ports A and B) was loaded with only the port A headstage present.*

With a live controller, this message also has a **Rescan Ports** button: connect the headstage, click it, and the waiting settings are applied straight away. (This screenshot was taken in playback mode, which has no ports to rescan, so the button isn't shown.)

The same message also lists channels the controller *does* detect that aren't in the settings file. Their settings are left as they were.

## Version notice in the status bar

A settings file saved by a different version of Intan RHX used to bring up a pop-up warning every time you loaded it. This version shows the notice in red in the status bar at the bottom of the window instead, and you don't have to click anything:

![Red status bar notice for a settings file saved with a different version](images/version-notice-status-bar.png)

To stop seeing it for a file, load the file and save it again (**File > Save Settings**) under the same name.

## Saving settings while running

**File > Save Settings** now works while the controller is running or recording. Saving doesn't interrupt acquisition, recording, or the display, even while the save dialog is open. Use it to keep thresholds or display changes that you made partway through a session.

Loading is different: settings files, probe maps, and the files the Spike Scope loads can only be loaded while the controller is stopped. This now includes **dragging a file onto a window**, which earlier versions allowed while running. Dropping a file while running does nothing. (A message box that came up while loading could pause the program long enough to stop the run with a *Software Buffer Overrun* error.)

---

**Next:** [Spike detection thresholds](Spike-Detection-Thresholds)
