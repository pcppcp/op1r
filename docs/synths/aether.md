---
layout: manual
title: "aether"
section: synths
order: 1
---

# aether

<img class="shot" src="../images/p/aether.png" alt="aether screen">
<p class="cap">The satellite dish turns with the tilt; the waves are the timbre. (host render; on the OP-1 the text is in its own font)</p>

**A tilt theremin: the key sets the note, tilting the OP-1 plays it.**

Synth engine · by pcppcp, screen by DAN76 / Rackes · plugin file `aether.op1p`

## How it works

The angle of the OP-1 when you press a key is "home". Tilting it forward or back bends the pitch, raising
its right side fades the volume out, and shaking it adds vibrato, like a theremin's antennas. It uses the OP-1's
accelerometer. Mono, legato and portamento are the stock play modes.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | pitch range at full tilt, 1 … 24 semitones | dead zone around home, 0 … 10° |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | timbre: sine … reedy | tilt for the full range, 20 … 60° |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | vibrato from shaking, 0 … ±½ semitone | vibrato rate 3 … 8 Hz |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | volume tilt: off … silent at 30° | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.

## Tips

Set the range to 12 and play octave swoops; in legato mode tilt between notes for slides.
