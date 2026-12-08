---
layout: manual
title: "drum+"
section: drums
order: 3
---

# drum+

<img class="shot" src="../images/c/drumplus_t1.png" alt="drum+ T1">

A drum type next to the stock drum (<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> in drum mode, `drum+`). It plays the same kit, sample and pad
regions as the stock drum, so a slot can switch between them without losing anything, and adds **per-pad sound
design**. Pressing a key selects (and plays) its pad.

## T1: play

| Encoder | Turn | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn | Press |
|---|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | pitch | fine tune | reverse |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | pitch envelope amount | pitch envelope time | play mode: gate, one-shot, loop, ping-pong |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | retrig count (off, 2 – 8) | retrig rate (1/8 … 1/64, synced) | choke group 1 – 4 |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | drive | volume | mono / poly pad |

## T2: envelope and tone

<img class="shot" src="../images/c/drumplus_wave.png" alt="drum+ T2">

| Encoder | Turn | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn | Press |
|---|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | attack | velocity sensitivity | per-pad envelope on / off |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | hold / decay | random start (humanize) | curve linear / exp |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | release | filter resonance | filter: off, LP, HP, BP |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | cutoff | cutoff by velocity / envelope | velocity target |

Kits are saved as normal drum kits with an extra entry, so a stock OP-1 still loads them (without the extras).
