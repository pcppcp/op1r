---
layout: manual
title: "bitsy"
section: effects
order: 1
---

# bitsy

<img class="shot" src="../images/p/bitsy.png" alt="bitsy screen">
<p class="cap">The pattern of the four operator rows and the read address. (host render; on the OP-1 the text is in its own font)</p>

**A lo-fi delay whose read head runs through AND / OR / XOR / MSK logic gates.**

Effect · by lessavyfav · plugin file `bitsy.op1p`

## How it works

The delay's read address is bent bitwise by four operators, so repeats play back out of order in glitchy
patterns. Page 1 is the pattern (an LFO can play it); the delay settings are on <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">. Red press opens the operators
page.

## Controls

| Encoder | Turn | Press, then turn (page 2) | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn |
|---|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | pattern nibble (bits 15 … 12) | – | time: synced 1/64 … 1/2, then free |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | nibble 10 | – | feedback |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | nibble 01 | – | clock: 500 Hz … 44.1 kHz |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | nibble 00 | operators page | mix |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
