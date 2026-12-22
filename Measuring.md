# Measuring

![Graph view](https://github.com/hg0mv/SWR-Next/blob/main/docs/screenshot-graph.png?raw=true)

## The screen

| Part | What it shows |
|---|---|
| Left | Band keys; the selected band is measured |
| Middle | The SWR curve of the band; the previous sweep in grey |
| Right | Big digital readout, analogue meter, best SWR, frequency, bandwidths, trend |
| Bottom | **Measure**, **All bands**, **Stop**, **Summary** / **Graph**, **Calibrate**, **Save CSV**, **Clear previous**, language |

Move the mouse over the graph to read a point.

## Keys

| Key | Action |
|---|---|
| **Space** | Measure the selected band / stop |
| **A** | Measure all bands |
| **Esc** | Stop the sweep |
| **Q** | Quit |

## One band

Select a band and press **Measure**. The curve is drawn point by point. The previous sweep of the same band stays on the graph in grey, so you can see what changed. **Clear previous** removes it.

## All bands and the summary

**All bands** measures every band in turn and then opens the **Summary**:

![Summary view](https://github.com/hg0mv/SWR-Next/blob/main/docs/screenshot-summary.png?raw=true)

| Column | Meaning |
|---|---|
| Band | band name |
| SWR | best (lowest) SWR on the band |
| Freq. (MHz) | where the best SWR was measured |
| 2:1 band | frequency range with SWR ≤ 2.0 |
| 1.5:1 band | frequency range with SWR ≤ 1.5 |
| Trend | where the resonance is (see [[Reading the Results]]) |

Click a row to open the curve of that band.

## Default bands

| Band | From | To |
|---|---|---|
| 160 m | 1.810 MHz | 2.000 MHz |
| 80 m | 3.500 MHz | 3.800 MHz |
| 60 m | 5.3515 MHz | 5.3665 MHz |
| 40 m | 7.000 MHz | 7.200 MHz |
| 30 m | 10.100 MHz | 10.150 MHz |
| 20 m | 14.000 MHz | 14.350 MHz |
| 17 m | 18.068 MHz | 18.168 MHz |
| 15 m | 21.000 MHz | 21.450 MHz |
| 12 m | 24.890 MHz | 24.990 MHz |
| 10 m | 28.000 MHz | 29.700 MHz |
| 6 m | 50.000 MHz | 52.000 MHz |

To measure a different range (a wider sweep around a resonance, or your country's band plan), add `band=` lines to the settings file – see [[Settings]].

## Language

The interface is English by default; the **Magyar** / **English** button switches it, and the choice is saved.