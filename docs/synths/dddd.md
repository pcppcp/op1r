---
layout: manual
title: "dddd"
section: synths
order: 8
---

# dddd

<img class="shot" src="../images/p/dddd.png" alt="dddd screen">
<p class="cap">The wasp. (host render; on the OP-1 the text is in its own font)</p>

**Harsh noise, paraphonic: one wall of noise that every held key adds to.**

Synth engine · by pcppcp · plugin file `dddd.op1p`

## How it works

The first key sets the pitch; further keys add feedback taps to the same wall instead of new voices. Blue
picks the source, green feeds it back (past about 80 % it screams), white destroys it, red moves everything at
random. A limiter keeps it from clipping.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <span class="k b">blue</span> | source: noise → crackle → chaos → metal (8 steps) | filter LP → BP → HP |
| <span class="k g">green</span> | feedback | loop spread |
| <span class="k w">white</span> | destroy: fold → clip → crush | rate crush 1 … 1/32 |
| <span class="k r">red</span> | hands: random movement, stutter at the top | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
