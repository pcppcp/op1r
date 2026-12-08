---
layout: manual
title: "stutter"
section: effects
order: 18
---

# stutter

<img class="shot" src="../images/p/stutter.png" alt="stutter screen">
<p class="cap">STUTTER. (host render; on the OP-1 the text is in its own font)</p>

**A beat-locked stutter: slices repeat on the grid, brake, reverse or gate.**

Effect · by Hundekraft · plugin file `stutter.op1p`

## How it works

The beat clock cuts time into slices; each slice may stutter (a dice roll), always landing on the grid.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | RATE: slice length | repeats per slice: 2 … 16 |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | MODE: repeat, brake, reverse, gate | – |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | SHAPE: edge softness / gate time | – |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | CHANCE | FREEZE |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
