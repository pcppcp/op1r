---
layout: manual
title: "clouds"
section: effects
order: 3
---

# clouds

<img class="shot" src="../images/p/clouds.png" alt="clouds screen">
<p class="cap">clouds. (host render; on the OP-1 the text is in its own font)</p>

**Granular textures: a fixed-point port of Mutable Instruments Clouds (granular mode).**

Effect · by pcppcp (Mutable Instruments Clouds by Emilie Gillet) · plugin file `clouds.op1p`

## How it works

The input is recorded into a 2.7 s buffer; grains are taken from it at the position you set, pitched,
windowed and scattered. Density below 50 % gives regular grains, above random ones. Red press freezes the buffer, so
the grains keep playing what was there.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | position in the buffer | pitch −24 … +24 semitones |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | size: grain length | dry / wet |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | density | reverb |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | texture: window shape, diffusion above 75 % | FREEZE (latch) |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
