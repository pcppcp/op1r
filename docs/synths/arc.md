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
| <span class="k b">blue</span> | current μ: clean sine → reedy buzz → relaxation scream | 2nd lamp ratio ½ … 2 (detents at 2/3, 3/4, 1, 5/4, 4/3, 3/2 …) |
| <span class="k g">green</span> | carbon: asymmetric electrode, even harmonics | coupling: off, beating / locking … chaos |
| <span class="k w">white</span> | hiss: plasma noise (the pitch wanders at high values) | brightness: key-tracked tilt |
| <span class="k r">red</span> | strike + sputter: pitch sag on attack, random re-strikes while held | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
