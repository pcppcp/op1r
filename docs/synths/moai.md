---
layout: manual
title: "moai"
section: synths
order: 18
---

# moai

<img class="shot" src="../images/p/moai.png" alt="moai screen">
<p class="cap">The moai. (host render; on the OP-1 the text is in its own font)</p>

**A Minimoog-style voice: three oscillators, noise, a transistor ladder with contour, 121 sounds.**

Synth engine · by moai contributors (via hundekraft) · plugin file `moai.op1p`

## How it works

Each key is a full voice with three band-limited oscillators (range, wave, interval, volume), noise, a
zero-delay ladder filter with resonance and a contour (filter envelope), plus the Model D's modulation. Blue on the
home view steps through 32 oscillator setups and 89 presets. **Pressing an encoder opens a detailed view**
(advanced panel, oscillators, filter, contour, analog) whose four knobs edit the rest.

## Controls

| Encoder | Turn | Press, then turn (page 2) | Shift + turn |
|---|---|---|---|
| <span class="k b">blue</span> | sound 000 … 120 | advanced view | detune |
| <span class="k g">green</span> | cutoff | oscillators view (again: next row) | drive |
| <span class="k w">white</span> | emphasis (resonance; 100 % self-oscillates) | filter view | contour amount |
| <span class="k r">red</span> | contour: none … plucks … slow swells | contour view | saturation |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
