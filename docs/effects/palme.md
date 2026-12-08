---
layout: manual
title: "palme"
section: effects
order: 11
---

# palme

<img class="shot" src="../images/p/palme.png" alt="palme screen">
<p class="cap">The palm leaf with its 12 strings and the speaker cone. (host render; on the OP-1 the text is in its own font)</p>

**The Ondes Martenot's "Palme" diffuseur: 12 sympathetic strings that ring with what you play.**

Effect · by ultralazr · plugin file `palme.op1p`

## How it works

Twelve Karplus-Strong strings, tuned chromatically above a root, are excited by the input. Métallique morphs
them into gong modes. **Latch** (red press) lifts the dampers: the strings collect what they hear and then hold their
fundamentals forever, so a chord turns into a drone.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | tuning: root C2 … B4 | métallique: palme → gong |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | sustain 0.25 … 30 s | damping: felt … wire |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | excite: drive into the strings | spread: detune ±35 cents |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | mix: dry … strings | LATCH (dampers off) |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
