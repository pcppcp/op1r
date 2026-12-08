---
layout: manual
title: "reedie"
section: synths
order: 23
---

# reedie

**A physical-model reed that goes from clarinet to oboe and on into pipes that were never built.**

Synth engine · by nvmsocool · plugin file `reedie.op1p`

## How it works

A nonlinear reed drives a two-tap bore. The tap at the bore's length behaves as a closed pipe (odd
harmonics: clarinet), the tap at twice the length as an open one (all harmonics: oboe); red blends them, continuously.
Breath noise, reed chatter and lip pressure shape the tone while the pitch stays locked. It uses the stock iter
screen.

## Controls

| Encoder | Turn |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | breath: player air, also how long the reed takes to speak (20 … 66 ms) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | buzz: reed chatter / rasp |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | bite: lip pressure, loose and breathy … bright and choked |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | bore: stuffed pipe … clarinet (25 %) … oboe (70 %) … leaky bell |
