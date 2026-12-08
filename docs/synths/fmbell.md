---
layout: manual
title: "fmbell"
section: synths
order: 11
---

# fmbell

<img class="shot" src="../images/p/fmbell.png" alt="fmbell screen">
<p class="cap">The bell: strike rings and the clapper follow what you play. (host render; on the OP-1 the text is in its own font)</p>

**Two-operator FM for bells, electric pianos and metallic plucks.**

Synth engine · by pcppcp · plugin file `fmbell.op1p`

## How it works

A modulator sine changes the phase of a carrier sine (frequency modulation). The ratio between them decides
whether the result is harmonic (whole and half ratios: piano, organ) or bell-like. The modulation index falls after
each note at the speed of white: fast for an electric piano, slow for a ringing bell. Red feeds the modulator back
into itself for a rougher, noisier tone.

## Controls

| Encoder | Turn |
|---|---|
| <span class="k b">blue</span> | ratio: modulator / carrier, 0.5 … 8 in half steps |
| <span class="k g">green</span> | index: how much the modulator moves the carrier (brightness) |
| <span class="k w">white</span> | decay of the index: bell-ness |
| <span class="k r">red</span> | feedback on the modulator |

## Tips

Ratio 1 or 2 with a quick index decay gives a Rhodes-like piano; ratio 3.5 with a slow decay a tubular bell.
