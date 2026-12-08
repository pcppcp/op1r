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
patterns. Page 1 is the pattern (an LFO can play it); the delay settings are on Shift. Red press opens the operators
page.

## Controls

| Encoder | Turn | Press, then turn (page 2) | Shift + turn |
|---|---|---|---|
| <span class="k b">blue</span> | pattern nibble (bits 15 … 12) | – | time: synced 1/64 … 1/2, then free |
| <span class="k g">green</span> | nibble 10 | – | feedback |
| <span class="k w">white</span> | nibble 01 | – | clock: 500 Hz … 44.1 kHz |
| <span class="k r">red</span> | nibble 00 | operators page | mix |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
