---
layout: manual
title: "percsyn"
section: synths
order: 20
---

# percsyn

<img class="shot" src="../images/p/percsyn.png" alt="percsyn screen">
<p class="cap">percsyn. (host render; on the OP-1 the text is in its own font)</p>

**One PO-32 / Microtonic drum sound across the keyboard; part of [perc](../drums/perc.html).**

Synth engine · by Serhii Tonkoshkuryk · plugin file `percsyn.op1p`

## How it works

A synthesised drum (oscillator with pitch bend, noise with filter, mix, drive, EQ). C4 plays the sound at
its own pitch. 10 built-in sounds plus up to 16 from a PO-32 transfer recorded into the slot's sample.

## Controls

| Encoder | Turn | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | pitch ±24 semitones | type: built-in, then transferred sounds |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | length: decays /10 … ×10 | distortion |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | punch: pitch drop, attack | level ±12 dB |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | tone: noise filter, EQ | – |
