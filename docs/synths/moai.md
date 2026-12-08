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

| Encoder | Turn | Press, then turn (page 2) | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn |
|---|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | sound 000 … 120 | advanced view | detune |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | cutoff | oscillators view (again: next row) | drive |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | emphasis (resonance; 100 % self-oscillates) | filter view | contour amount |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | contour: none … plucks … slow swells | contour view | saturation |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
