---
layout: manual
title: "monolit"
section: synths
order: 19
---

# monolit

<img class="shot" src="../images/p/monolit.png" alt="monolit screen">
<p class="cap">A monolith in a night landscape: the ridge is the filter, the rings the oscillators. (host render; on the OP-1 the text is in its own font)</p>

**A three-oscillator ladder synth for bass and lead, on macro knobs.**

Synth engine · by Hundekraft · plugin file `monolit.op1p`

## How it works

Four polyBLEP saws (shape picks how many and how) into a zero-delay four-pole ladder. Contour is the filter
envelope: left half plucks, right half swells. Heat drives the filter's output back into the mixer, then resonates,
then self-oscillates. Each knob moves several settings along a tuned path.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | shape: one saw … wide stack | body: osc 3 interval (sub, unison, fifth, octave, sub 2) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | cutoff 80 Hz … 12.8 kHz (+ one octave), key tracking | velocity amount |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | contour: plucks … swells | age: drift and cutoff spread |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | heat: fuller → resonant → self-oscillating | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
