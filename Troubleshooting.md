# Troubleshooting

| Problem | What to do |
|---|---|
| The port cannot be opened | Check `port=` in the settings file. Windows: use the **Enhanced** COM port. Linux: add your user to the `dialout` group and log in again. Close other programs that use the CAT port (WSJT-X, flrig, loggers). |
| No answer from the radio | `baud=` must match menu 05-06 CAT RATE. Check menus 05-07 and 05-08 (see [[Installation]]). |
| The COM ports do not appear (Windows) | Install the Silicon Labs CP210x driver. |
| "The radio did not accept the power setting" | The sweep stopped for safety. Check that the radio is not locked and that the power can be set on that band, then try again. |
| The sweep stopped because the power rose | The output power jumped during the sweep. Check the cables, the antenna and any amplifier. |
| Points at the band edges are missing | The radio gave no output power there (for example outside its TX range). These points are marked invalid. |
| The curve is flat at 1.0–1.2 everywhere | The antenna tuner is still on. Switch it off. |
| The SWR values differ from my analyser | The default table is an estimate. Run the [[Calibration]]. |
| The curve has steps | This is the resolution of the FT-891 meter; see [[Reading the Results]]. |
| Someone heard my voice during a sweep | In FM and AM the microphone is live. Keep quiet, unplug the microphone, or use `mode=CW`. |

## Reporting a problem

Open an issue on GitHub and include:

- the program version (shown in the title bar),
- Windows or Linux,
- the radio and how it is connected,
- the message the program showed,
- if possible, the settings file (without personal data), a CSV export and a screenshot.