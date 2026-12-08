---
layout: manual
title: "elg"
section: synths
order: 9
---

# elg

<img class="shot" src="../images/p/elg.png" alt="elg screen">
<p class="cap">The moose. (host render; on the OP-1 the text is in its own font)</p>

**A drone synth: three slowly moving saws per voice, growl and a resonant filter.**

Synth engine · by Hundekraft · plugin file `elg.op1p`

## How it works

Three saws per voice (root, a detuned root, a third voice at an interval above) into a growl drive and a
two-pole low-pass, with a slow LFO sweeping the cutoff and drifting the pitch.

## Controls

| Encoder | Turn |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | interval of the third voice: unison, fifth, octave, octave + fifth, two octaves |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | detune, up to ±20 cents |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | timbre: cutoff and growl |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | movement: LFO on cutoff and level, pitch drift |
