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

| Encoder | Turn | Shift + turn |
|---|---|---|
| <span class="k b">blue</span> | pitch ±24 semitones | type: built-in, then transferred sounds |
| <span class="k g">green</span> | length: decays /10 … ×10 | distortion |
| <span class="k w">white</span> | punch: pitch drop, attack | level ±12 dB |
| <span class="k r">red</span> | tone: noise filter, EQ | – |
