---
layout: manual
title: "pitch delay"
section: effects
order: 12
---

# pitch delay

<img class="shot" src="../images/p/pitch_delay.png" alt="pitch delay screen">
<p class="cap">pitch delay. (host render; on the OP-1 the text is in its own font)</p>

**Repeats pitch-shifted by 0 … +12 semitones or just intervals.**

Effect · by ESC_CODE (after SoundHack +pitchdelay) · plugin file `pitch_delay.op1p`

## How it works

Two crossfaded heads shift each repeat; feedback stacks the shifts into rising arpeggios.

## Controls

| Encoder | Turn | Press, then turn (page 2) | Shift + turn |
|---|---|---|---|
| <span class="k b">blue</span> | time 1 ms … 1 s | – | – |
| <span class="k g">green</span> | feedback 0 … 200 % | – | – |
| <span class="k w">white</span> | pitch 0 … +12 and just intervals | octave −3 … +3 | – |
| <span class="k r">red</span> | mix | – | loop depth |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
