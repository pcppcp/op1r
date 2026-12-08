---
layout: manual
title: "windwood"
section: synths
order: 29
---

# windwood

**A clarinet by physical modelling, fitted to recordings of a real one, playable over the whole keyboard.**

Synth engine · by nvmsocool · plugin file `windwood.op1p`

## How it works

Reed, air flow and bore are simulated sample by sample; an optimiser fitted every constant to recordings of
a real clarinet. Unlike the real instrument there is no register break, so the low register's tone carries on over
the keyboard. The stock envelope's attack is the breath's crescendo (about 135 ms matches the recordings). Playing
legato keeps the air column, as a slur.

## Controls

| Encoder | Turn |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | breath: how hard you blow (soft: sine-like and slow; loud: bright and reedy) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | growl: centre none, down a hummed growl, up flutter-tongue |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | bore: brightness of the bell reflection |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | air: breath noise |
