# Trimming an Antenna

SWR Next is made for the moment when you stand next to an antenna with wire cutters. The grey previous curve and the trend help you to change it in small steps.

## The method

1. Switch off the tuner. Measure the band.
2. Read the **trend** and the frequency of the best SWR (see [[Reading the Results]]).
3. Change the antenna a little.
4. Measure again. The previous curve is shown in grey: did the minimum move the right way?
5. Repeat until the minimum is where you want it, usually in the part of the band you use most.

## Which way?

| What you see | Antenna | What to do (dipole, vertical, end-fed wire) |
|---|---|---|
| Better upward, minimum above the band | too short | lengthen |
| Better downward, minimum below the band | too long | shorten |
| Minimum in the band, but at the wrong end | almost right | small correction in the same direction |

## How much?

The resonant frequency changes roughly in proportion to the length. A first estimate:

```
new length = old length × (measured resonance ÷ wanted frequency)
```

Example: a 40 m dipole resonates at 6.900 MHz; you want 7.100 MHz. 6.900 ÷ 7.100 = 0.972, so shorten the whole antenna by about 2.8 % – on a dipole, from both legs equally.

Cut less than the estimate, then measure again: wire can be shortened easily, but not lengthened. Folding the end back and twisting it is a good way to try before cutting.

## Multiband antennas

For a multiband antenna (fan dipole, trap dipole, off-centre fed, end-fed), use **All bands** and the summary. A change for one band often moves the others too, so check all bands after every step.

## Things that move the curve

- The height above ground, the angle of an inverted V, nearby objects and wet weather all change the resonance a little.
- Measure in the final position. A curve measured with the antenna lowered for trimming will shift when it is raised again.