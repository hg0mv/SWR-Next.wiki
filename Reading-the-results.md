# Reading the Results

## Best SWR and frequency

The lowest SWR measured on the band, and where it was. If several neighbouring points have the same lowest value, the middle of them is shown.

## 2:1 and 1.5:1 bandwidth

The continuous frequency range around the best point where the SWR stays at or below 2.0 (or 1.5). Most transceivers give full power up to SWR 1.5–2.0 without a tuner.

## Trend

The trend tells you where the resonance is compared with the band:

| Trend | Meaning | For a wire antenna |
|---|---|---|
| **resonant in band** | the lowest SWR is inside the band, with higher values on both sides | fine |
| **better upward** | the SWR falls towards the top of the band: the resonance is **above** the band | the antenna is too **short** |
| **better downward** | the SWR falls towards the bottom of the band: the resonance is **below** the band | the antenna is too **long** |
| **flat** | no clear direction | the band is far from resonance, or the antenna is broadband (or a tuner is still on) |

See [[Trimming an Antenna]].

## Why the curve has steps

The FT-891 reports its SWR meter as a number from 0 to 255, but in steps of about 13. That is only about 20 different values over the whole scale, so the curve is stepped. The shaded band around the curve shows this resolution: the true value is somewhere inside it.

Software cannot make the radio's meter finer. For precise values, use an antenna analyser. For comparing two sweeps – before and after a change – the steps are good enough.

The `display=` setting chooses the drawing: `steps`, `line`, or `auto`.

## Grey curve

The previous sweep of the same band stays on the graph in grey. After a change on the antenna, measure again and compare directly. **Clear previous** removes the grey curve.

## Accuracy

Until you calibrate, the SWR values come from an estimated table. The **shape** of the curve and the **frequency** of the minimum are reliable; the exact SWR numbers become correct after [[Calibration]].