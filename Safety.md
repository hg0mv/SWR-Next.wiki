# Safety

SWR Next **transmits** with your radio. You are responsible for every transmission, as with any other operation.

## What the program sends

- A short carrier on every measuring point, by default **5 W in FM** (`power=`, `mode=`).
- One carrier lasts at most **2 seconds**. With the built-in FT-891 CAT a separate timer switches TX off even while the window is stalled, and the program reads back that the radio stopped. If it cannot confirm that, it warns you: **switch the radio off**. With Hamlib the time limit is checked by the main loop only. (Version 0.5.1-beta or newer.)
- 41 points per band by default (`points=`), with a pause between them.

## Before a sweep

- **Listen first.** The frequencies of the band must be clear.
- **In FM and AM mode the microphone is live.** Keep quiet during a sweep, or unplug the microphone: CAT TX works without it. CW and RTTY carriers do not use the microphone.
- Use a power the antenna, the feed line and any amplifier can take. Do not measure with a linear amplifier switched on.
- Check that the band limits match your licence. Custom bands can be set with `band=` (see [[Settings]]); the 60 m band in particular differs from country to country.

## What the program checks

- The power is set **after each band change** (the FT-891 stores power per band) and **read back**. If the radio does not confirm it, the sweep stops.
- If the output power suddenly rises well above the first point's level, the sweep stops.
- A point where the radio gave no output power is marked invalid and is not used.

## Restoring the radio

At the end of a sweep – and also after **Stop**, after closing the window or after an error – the original frequency, mode, power, repeater shift and tuner state of every band that was touched are restored.