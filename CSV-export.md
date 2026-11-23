# CSV Export

**Save CSV** writes the measured points to a text file:

| View | File |
|---|---|
| Graph of one band | `swrnext_<band>m_<date>_<time>.csv` |
| Summary | `swrnext_all_<date>_<time>.csv` (all measured bands) |

The files go to the home folder on Linux and to **Documents** on Windows. The status line shows the full path.

## Format

```
band,freq_hz,swr,raw,po_raw,valid
40,7000000,1.85,82,96,1
```

| Column | Meaning |
|---|---|
| `band` | band name |
| `freq_hz` | frequency in Hz |
| `swr` | SWR from the current calibration table |
| `raw` | raw SWR meter value from the radio (0–255) |
| `po_raw` | raw output power meter value |
| `valid` | `1` = good point, `0` = the radio gave no output power here |

Because the raw values are saved too, a file can be recalculated later with a better calibration.

The files open in LibreOffice Calc or Excel; plot `freq_hz` against `swr` to compare antennas or seasons.