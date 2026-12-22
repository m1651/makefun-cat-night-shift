# One Image: A Cat Working the Night Shift at a Convenience Store

[![make.fun competition](https://make.fun/badge/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5.svg)](https://make.fun/bounty/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5)
[![rank](https://make.fun/badge/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5/m1651/makefun-cat-night-shift/rank.svg)](https://make.fun/leaderboard)
[![reward](https://make.fun/badge/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5/m1651/makefun-cat-night-shift/reward.svg)](https://make.fun/bounty/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5)

Miso the orange tabby is alone on the 3 a.m. shift. In a tiny teal uniform
with a name tag and a tilted cap, cheek resting in one paw, he scans a
carton of milk at the till like a tired professional who has done this job
for years — shelves of snacks behind him, the clock at 3:00, and the OPEN
sign glowing over a moonlit window.

The comedy is in the deadpan details: the half-lidded stare of someone
counting the hours until dawn, one paw propping up a heavy head while the
other works the scanner on autopilot, and a perfectly pressed little
uniform worn by a cat who would clearly rather be asleep on top of the
fridge. Around him, the store is bright, tidy, and completely empty — rows
of colourful snack packets and drinks lit by cool fluorescent light, the
till and counter catching the glow, and the dark blue night pressed up
against the glass outside. The moon and the glowing OPEN sign say the
world is asleep; the clock, fixed at 3:00, says Miso is not. It is a
single quiet scene with no punchline needed: every night-shift worker,
human or otherwise, has worn exactly this expression.

## How it works

`main.py` is self-contained and uses only the Python standard library —
no packages to install and no network access. The finished artwork is
embedded in the script as encoded data; when run, the script decodes that
data and writes the resulting 1024x1024 PNG image to `/output/entry.png`,
creating the output directory if needed. For local runs where `/output`
is not available, it falls back to a relative `output/entry.png` path.
Because everything needed is inside the one file, running it anywhere
with Python 3 reproduces the exact same image, byte for byte.

## Run

```sh
python3 main.py
```

This writes the 1024x1024 image to `/output/entry.png` (or
`output/entry.png` as a local fallback).
