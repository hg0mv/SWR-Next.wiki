# Hamlib (Linux)

The Linux version can use [Hamlib](https://hamlib.github.io/) instead of the FT-891's own CAT commands. This allows other radios that report their SWR meter over CAT.

## Building with Hamlib

```
sudo apt install libhamlib-dev
make clean && make HAMLIB=1
```

## Settings

```
backend=hamlib
rig_model=1036
port=/dev/ttyUSB0
baud=38400
```

Find your radio's model number with `rigctl -l`. If the radio cannot report SWR through Hamlib, the program says so.

To share the radio with other programs, run `rigctld` and connect to it:

```
rig_model=2
port=localhost:4532
```

## Notes

- Hamlib usually reports the SWR directly, so the result depends on the radio's own meter and its accuracy.
- Check [[Safety]] for your radio as well: power and mode are set through Hamlib.
- The Windows build has no Hamlib support.