---
layout: manual
title: "in a room"
section: effects
order: 8
---

# in a room

<img class="shot" src="../images/p/in_a_room.png" alt="in a room screen">
<p class="cap">The room, the loop and the generation counter. (host render; on the OP-1 the text is in its own font)</p>

**Alvin Lucier's *I am sitting in a room* as a looping FX: every pass plays the loop through a room again.**

Effect · by ultralazr · plugin file `in_a_room.op1p`

## How it works

Press red to record the input (generation 0). Every pass of the loop plays it through a room model,
normalises it and writes it back: the room's resonances grow and the words melt. The counter shows the generation.
The loop can be free or tempo-synced.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | SIZE: longest wall 0.8 … 8 m | LOOP: free 0.5 … 7.6 s or synced 1/16 … 2 bars |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | SHAPE: cube, golden, bolt, lucier | ABSORB: high loss per generation |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | ERODE: how hard each pass is filtered | – |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | MIX | LATCH: new capture (synced: arms it) |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
