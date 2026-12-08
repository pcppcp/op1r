---
layout: manual
title: "granular"
section: synths
order: 12
---

# granular

<img class="shot" src="../images/p/granular.png" alt="granular screen">
<p class="cap">The recording as a dotted bar, the grains riding the wave. (host render; on the OP-1 the text is in its own font)</p>

**Plays the slot's own sample as clouds of short grains: frozen textures, stretched vowels, shimmering pads.**

Synth engine · by pcppcp, displayname808 · plugin file `granular.op1p`

## How it works

The engine reads the sample of its synth slot. Every note starts grains, short windowed pieces of the
recording, at the position you choose; size, spray and density shape the cloud and the pitch follows the key.
Press **input** on a granular slot for "keyboard to sample": record straight into the slot (it stays granular).
White press opens the sample browser (the sampler presets), as on sampler+.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <span class="k b">blue</span> | position: where in the recording grains start | – |
| <span class="k g">green</span> | size: grain length | page 2: grain window shape (6 steps) |
| <span class="k w">white</span> | spray: random spread of the start | sample browser |
| <span class="k r">red</span> | density: grains per second / overlap | page 2: sample gain 0 … 4× |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.

## Tips

Record a vowel or a chord with input, then move blue slowly: the sound freezes where you leave it.
