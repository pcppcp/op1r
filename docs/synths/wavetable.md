---
layout: manual
title: "wavetable"
section: synths
order: 28
---

# wavetable

<img class="shot" src="../images/p/wavetable.png" alt="wavetable screen">
<p class="cap">The oscilloscope stack: the engine's own wavetable. (host render; on the OP-1 the text is in its own font)</p>

**Two detuned wavetable oscillators into an analog-style ladder.**

Synth engine · by Hundekraft · plugin file `wavetable.op1p`

## How it works

Two oscillators read a morphing table (sine → warm → triangle → saw → square → pulse → vocal → digital) and
go into a four-pole ladder whose drive rises with the resonance.

## Controls

| Encoder | Turn |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | wave position |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | detune, 0 … ±14 cents |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | cutoff 30 Hz … 16 kHz |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | resonance (up to self-oscillation) |
