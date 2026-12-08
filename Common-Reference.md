# Common reference

A common reference removes noise that every channel picks up at once, such as movement artifacts, chewing, licking, or electrical noise from equipment in the room. At every sample, the program takes the **average** or the **median** of the enabled amplifier channels and subtracts it from each of them. What remains is the activity that differs between channels, which is usually the activity you care about.

Intan's program can only reference a channel to *one* other channel (**Set Ref** in Selection Properties; see Intan's guide). This version adds a common reference over many channels, on the **Reference** tab of the control panel.

![The Reference tab with Show in waveform display turned on](images/reference-tab.png)

> ⚠️ **Read this before using "Apply to saved data".** It changes what is recorded. The unreferenced signals are **not kept** and can't be recovered from the data file. If you aren't sure, use **Show in waveform display** instead: it only changes what you see.

## The two options

| | **Show in waveform display** | **Apply to saved data** |
|---|---|---|
| What changes | Only the amplifier waveforms in the main display | Everything: saved waveforms, spike detection, the main display, the Spike Scope and other analysis tools, audio, and data sent to remote-control software |
| Your data files | Unchanged | Referenced. The original signals aren't saved. |
| When you can change it | At any time, even while recording | Only while the controller is stopped |
| Filtering | The reference is calculated after filtering | The reference is subtracted before filtering |

You can use either option on its own. When **Apply to saved data** is on, the display already shows referenced data, so **Show in waveform display** is checked and grayed out.

Turning on **Apply to saved data** asks you to confirm first.

## Settings

- **Channels**: **All Enabled Channels** uses every enabled amplifier channel, on all ports, to make one reference. **Each Port Separately** makes a separate reference for each port from that port's own channels. Use this when you record from two or more headstages in different places.
- **Method**: **Average** or **Median**. The median is less affected by one or two channels that are very noisy or that carry a big spike.

Only **enabled** channels are used. To keep a broken or very noisy channel out of the reference, disable it (uncheck **Enable** in Selection Properties).

While **Apply to saved data** is on and the controller is running, **Channels** and **Method** are locked. Stop the controller to change them.

## How to tell that it is on

The line under the options says which mode is in use. **Apply to saved data** is shown in red. The status bar at the bottom of the main window also shows a note for as long as either option is on, whichever tab is open:

![Status bar note: Common reference: display only (saved data not referenced)](images/reference-status-bar.png)

With **Apply to saved data** the note is red: *Common reference: applied to saved data*.

## Things to know

- **Channels with Set Ref.** If any channels have a reference chosen with **Set Ref**, the Reference tab tells you how many.
  - With **Show in waveform display**, that per-channel reference is still applied to the data, and the common reference is calculated from the channels after it has been subtracted.
  - With **Apply to saved data**, the per-channel references are **not used**. The common reference replaces them for as long as it is on.
- **Slow computers.** If the computer can't keep up with **Show in waveform display** (calculating it takes more than about a third of the time for ten screen refreshes in a row), the program turns it off and shows a red note on the Reference tab. You can turn it on again; if it keeps turning off, try **Average**, which is quicker to calculate than **Median**.
- **The data file doesn't record it.** Intan's file format has no place to note that a common reference was applied. To find out later, open the `settings.xml` that the program writes into the recording folder at the start of every recording: `CommonReferenceSaveEnabled="True"` means the data were referenced.
- **Settings files carry these options.** Loading a settings file that was saved with **Apply to saved data** on turns it on again, without asking. Check the status bar after loading a settings file you got from someone else.

---

**Next:** [Digital channel display](Digital-Channel-Display)
