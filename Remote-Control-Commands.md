# Remote control commands

*This page is for people who control the program from an experiment script over the network (TCP). If you only use the program's windows, you can skip it.*

Intan's user guide describes remote control under *TCP Control*: connecting with **Network > Remote TCP Control**, and the `get`, `set` and `execute` commands. Everything there still works. This version adds the following.

## New settings

These work with `get` and `set` like any other setting, and they are saved in settings files.

**Audio** (global):

| Setting | Values |
|---|---|
| `AudioMode` | `Waveform` or `SpikeTones` |
| `AudioSpikeToneChannels` | `Selected` or `AllEnabled` |
| `AudioToneDurationMilliseconds` | 5 to 200 |
| `AudioToneMinFrequencyHertz` | 100 to 12000 |
| `AudioToneMaxFrequencyHertz` | 100 to 12000 |

**Digital lines** (one per digital input or output; put the channel name in front, as for other channel settings):

| Setting | Values |
|---|---|
| `DigitalPlotStyle` | `Line` or `Block` |
| `DigitalInvert` | `True` or `False` |
| `DigitalOverlayEdges` | `None`, `Onset`, `Offset` or `Both` |
| `DigitalOverlayShade` | `True` or `False` |

Examples:

```
set AudioMode SpikeTones
set DIGITAL-IN-03.DigitalPlotStyle Block
set DIGITAL-IN-03.DigitalOverlayEdges Both
set DIGITAL-IN-04.DigitalOverlayShade True
```

## Changed commands

- `execute SaveSettingsFile <path>` now also works **while the controller is running or recording**. Loading a settings file still requires the controller to be stopped.
- The file names given to `LoadSettingsFile`, `SaveSettingsFile`, `LoadStimulationSettingsFile` and `SaveStimulationSettingsFile` **keep their upper and lower case**. Before, they were changed to lower case, which pointed to the wrong file on computers whose file names are case-sensitive, such as Linux. Command and setting names are still case-insensitive.

## Not available remotely

Unit boxes, automatic units, Auto Threshold, and the Recent Settings options can only be used from the program's windows. Spike data sent over TCP carries no unit labels; it is the same as in Intan's version.
