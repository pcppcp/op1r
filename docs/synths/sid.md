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
oscillators and a resonant low-pass; the stock <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> envelope is the amplitude.

## Controls

| Encoder | Turn |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | mode: triangle, saw, pulse, noise, sync, ring |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | blend / pulse width / ratio (depends on the mode) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | cutoff |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | resonance |
