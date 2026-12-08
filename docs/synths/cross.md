---
layout: manual
title: "cross"
section: synths
order: 7
---

# cross

<img class="shot" src="../images/p/cross.png" alt="cross screen">
<p class="cap">CROSS. (host render; on the OP-1 the text is in its own font)</p>

**A monophonic bass voice in the spirit of a classic three-oscillator ladder synth, for French-touch lines.**

Synth engine · by Bomb-X · plugin file `cross.op1p`

## How it works

Two oscillators and a sub run into a four-pole ladder filter with its own envelope, then into a
level-compensated drive. Monophonic in every play mode with last-note priority: letting go hands the voice back to
the newest key still held, legato, without restarting the filter envelope. From
[Bombix34/CROSS](https://github.com/Bombix34/CROSS).

## Controls

| Encoder | Turn | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | cutoff, 20 Hz … 14 kHz (2/3 key tracking) | wave: saw → saw + sub → square + sub → narrow pulse |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | resonance (the bass stays) | detune of oscillator 2: 0 … 25 cents, a fifth, an octave |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | env: how far the filter envelope opens, 0 … 6 octaves | filter decay 5 ms … 2 s |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | drive | – |
