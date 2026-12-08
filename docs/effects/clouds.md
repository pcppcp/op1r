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
| <span class="k b">blue</span> | position in the buffer | pitch −24 … +24 semitones |
| <span class="k g">green</span> | size: grain length | dry / wet |
| <span class="k w">white</span> | density | reverb |
| <span class="k r">red</span> | texture: window shape, diffusion above 75 % | FREEZE (latch) |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
