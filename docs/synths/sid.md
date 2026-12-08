---
layout: manual
title: "sid"
section: synths
order: 24
---

# sid

<img class="shot" src="../images/p/sid.png" alt="sid screen">
<p class="cap">SID. (host render; on the OP-1 the text is in its own font)</p>

**Six voices, each a three-oscillator mini-chip after the C64's SID.**

Synth engine · by Hermit (cRSID), adaptation Hundekraft · plugin file `sid.op1p`

## How it works

Oscillator and filter primitives and 8580 tables from cRSID by Hermit (Mihaly Horvath). Each voice has three
oscillators and a resonant low-pass; the stock T2 envelope is the amplitude.

## Controls

| Encoder | Turn |
|---|---|
| <span class="k b">blue</span> | mode: triangle, saw, pulse, noise, sync, ring |
| <span class="k g">green</span> | blend / pulse width / ratio (depends on the mode) |
| <span class="k w">white</span> | cutoff |
| <span class="k r">red</span> | resonance |
