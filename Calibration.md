# Calibration

The FT-891 reports its SWR meter as a raw value from 0 to 255. SWR Next converts it to SWR with an **estimated** table until you calibrate. Calibration with a few known loads makes the numbers correct for your radio.

## What you need

Non-inductive resistors or dummy loads, rated for at least 5 W:

| Load | SWR | How to make it |
|---|---|---|
| 50 ohm | 1.0 | a dummy load |
| 25 ohm | 2.0 | two 50 ohm loads in parallel |
| 100 ohm | 2.0 | |
| 16.7 ohm | 3.0 | three 50 ohm loads in parallel |
| 150 ohm | 3.0 | |
| 12.5 ohm | 4.0 | four 50 ohm loads in parallel |
| 200 ohm | 4.0 | |
| 250 ohm | 5.0 | |

At least one load with an SWR other than 1.0 is needed. More loads give a better table.

## The wizard

1. Switch off the tuner. Select the band you want to calibrate on.
2. Open **Calibrate**.
3. Connect a load to the antenna socket and click its button. The program measures it with a short carrier in the middle of the selected band, and records the point.
4. Repeat with the other loads.
5. Press **Save calibration**. The table is written to the settings file as `cal=raw,swr` lines, and all curves on the screen are recalculated.

**Clear points** starts the wizard again; **Restore defaults** goes back to the estimated table.

If a higher SWR load gives a lower raw value than a lower SWR load, the wizard asks you to measure again: usually a connection was loose.

## Limits

Calibration corrects the scale, but not the resolution: the radio's meter still has about 20 steps. See [[Reading the Results]].