---
layout: manual
title: "supersaw"
section: synths
order: 25
---

# supersaw

<img class="shot" src="../images/p/supersaw.png" alt="supersaw screen">
<p class="cap">The chainsaw: the chain is the waveform, the parts light up with their knobs. (host render; on the OP-1 the text is in its own font)</p>

**A thick lead and pad voice: two detuned saws over a sub sine, driven into a soft clip.**

Synth engine · by pcppcp · plugin file `supersaw.op1p`

## How it works

Each voice plays two sawtooth oscillators, the second detuned against the first so they beat, and a sine one
octave below. Green morphs the saws into squares (the pulse comes from a second saw phase offset against the first).
The sum goes into a soft clip whose amount is the drive.

## Controls

| Encoder | Turn |
|---|---|
| <span class="k b">blue</span> | detune: the second saw against the first (beating) |
| <span class="k g">green</span> | shape: saw … square |
| <span class="k w">white</span> | sub: level of the sine one octave below |
| <span class="k r">red</span> | drive: soft-clip amount |

## Tips

Little detune and no sub for a clean lead; detune up with the sub for a supersaw pad. Drive glues a chord together.
