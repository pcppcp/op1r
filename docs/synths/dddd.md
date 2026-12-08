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
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | source: noise → crackle → chaos → metal (8 steps) | filter LP → BP → HP |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | feedback | loop spread |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | destroy: fold → clip → crush | rate crush 1 … 1/32 |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | hands: random movement, stutter at the top | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
