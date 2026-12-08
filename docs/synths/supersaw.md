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
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | detune: the second saw against the first (beating) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | shape: saw … square |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | sub: level of the sine one octave below |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | drive: soft-clip amount |

## Tips

Little detune and no sub for a clean lead; detune up with the sub for a supersaw pad. Drive glues a chord together.
