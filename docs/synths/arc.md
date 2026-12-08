---
layout: manual
title: "arc"
section: synths
order: 3
---

# arc

<img class="shot" src="../images/p/arc.png" alt="arc screen">
<p class="cap">The two carbons with the arc between them; the phase portrait of the last voice as a comet trail. (host render; on the OP-1 the text is in its own font)</p>

**William Duddell's singing arc (1899): an arc lamp that oscillates, from a clean sine to a screaming buzz.**

Synth engine · by ultralazr · plugin file `arc.op1p`

## How it works

Each voice is a Van der Pol oscillator (a "lamp") with plasma noise, a strike transient and an optional
second lamp coupled to the first. The oscillator runs in its own time, so the waveform is the same on every key,
and a measured table keeps it in tune at every setting.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | current μ: clean sine → reedy buzz → relaxation scream | 2nd lamp ratio ½ … 2 (detents at 2/3, 3/4, 1, 5/4, 4/3, 3/2 …) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | carbon: asymmetric electrode, even harmonics | coupling: off, beating / locking … chaos |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | hiss: plasma noise (the pitch wanders at high values) | brightness: key-tracked tilt |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | strike + sputter: pitch sag on attack, random re-strikes while held | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
