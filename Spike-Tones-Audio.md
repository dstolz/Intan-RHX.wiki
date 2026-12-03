# Spike Tones audio

Intan's program lets you listen to one channel at a time through the computer's speakers (see *Audio* in Intan's user guide). **Spike Tones** is a second way to listen: the program plays a short tone every time a spike is detected, and each channel has its own pitch. You can monitor a whole probe by ear: a busy channel sounds as a busy note, and a response across many channels sounds as a chord.

![PC Audio controls with Mode set to Spike Tones](images/audio-spike-tones.png)

## Turning it on

The controls are in the **PC Audio** box on the **Audio/Analog** tab of the control panel.

1. Check **Enable** and set the **Volume**, as for normal audio.
2. Set **Mode** to **Spike Tones**. (**Waveform** is Intan's normal audio of one channel.)
3. Next to it, choose which channels to listen to:
   - **Selected Channels**: the channels selected in the main display. Click a channel name to select it; Ctrl-click or Shift-click to select more.
   - **All Enabled Channels**: every enabled amplifier channel.

   **Tones: 64 ch** (shown under Enable) tells you how many channels are being monitored.
4. Adjust the **Tone** settings if you like:
   - the length of each tone (5 to 200 ms; default 15 ms), and
   - the lowest and highest pitch (100 to 12,000 Hz; default 400 to 4,000 Hz).

Pitches are spread evenly from the lowest to the highest, in port and channel order: the first monitored channel gets the lowest note and the last gets the highest.

## Things to know

- A tone sounds for each **detected** spike, so the [thresholds](Spike-Detection-Thresholds) decide what you hear. Spikes flagged as likely artifacts are silent.
- If a channel fires again while its tone is still playing, the tone is extended instead of restarted, so fast firing sounds like a continuous note.
- When many channels fire together, the sound is softened instead of distorting.
- The audio filter (e.g. **HIGH**) and the **Noise Slicer** only apply to **Waveform** mode, so they are greyed out in Spike Tones mode.
- The mode, channel choice and tone settings are saved in your settings file.

---

**Next:** [Digital channel display](Digital-Channel-Display)
