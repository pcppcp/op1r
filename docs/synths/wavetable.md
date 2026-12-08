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
| <span class="k b">blue</span> | wave position |
| <span class="k g">green</span> | detune, 0 … ±14 cents |
| <span class="k w">white</span> | cutoff 30 Hz … 16 kHz |
| <span class="k r">red</span> | resonance (up to self-oscillation) |
