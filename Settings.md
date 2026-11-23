# Settings

The settings file is plain text:

| System | File |
|---|---|
| Linux | `~/.config/swrnext/swrnext.conf` |
| Windows | `%APPDATA%\swrnext\swrnext.conf` |

It is created at the first start. Edit it while the program is closed.

## All keys

| Key | Default | Meaning |
|---|---|---|
| `port` | `/dev/ttyUSB0` / `COM3` | CAT port (the FT-891's Enhanced port) |
| `baud` | 38400 | CAT speed, must match menu 05-06 |
| `power` | 5 | measuring power in watts (5–100) |
| `mode` | FM | carrier mode: FM, AM, RTTY, CW |
| `points` | 41 | points per band |
| `settle_ms` | 200 | wait after TX on, before reading |
| `off_ms` | 250 | pause between points |
| `lang` | en | `en` or `hu` |
| `backend` | native | `native` (FT-891 CAT) or `hamlib` |
| `rig_model` | 1036 | Hamlib model number (`rigctl -l`) |
| `display` | auto | `auto`, `steps` or `line` |
| `meter_step` | 13 | meter step size in raw units |
| `band=` | | custom band: `name,from_Hz,to_Hz` |
| `cal=` | | calibration point `raw,swr` (written by the wizard) |

## Custom bands

```
band=40,7000000,7200000
band=80,3500000,3800000
```

Your own `band=` lines replace the default list. Use them for a different band plan, or to sweep wider around a resonance that is outside the band.

## Command line

| Option | Meaning |
|---|---|
| `-p PORT` | CAT port |
| `-b BAUD` | CAT speed |
| `-w WATT` | measuring power |
| `-n POINTS` | points per band |
| `--demo` | demo mode, no radio, nothing transmitted |

## Tips

- More points give a smoother curve but take longer and transmit more.
- If the readings look unstable, increase `settle_ms`.
- Use CW or RTTY as `mode=` if you do not want a live microphone during the sweep.