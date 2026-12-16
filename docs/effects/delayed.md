---
layout: manual
title: "delayed"
section: effects
order: 4
---

# delayed

<img class="shot" src="../images/p/delayed.png" alt="delayed screen">
<p class="cap">delayed. (host render; on the OP-1 the text is in its own font)</p>

**A delay up to 1 s with feedback to 200 % through a resonant filter, an LFO on the time and freeze.**

Effect · by ESC_CODE (after SoundHack +delay) · plugin file `delayed.op1p`

## How it works

Part of ESC_CODE's Delay Trio, after Tom Erbe's SoundHack +delay.

## Controls

| Encoder | Turn | Press, then turn (page 2) | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn |
|---|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | time 1 ms … 1 s; turned further: tempo sync 1/32 … 2/1 | – | LFO rate |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | feedback 0 … 200 % | – | LFO depth |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | filter | resonance | LFO shape: sine, tri, square, up, down, rand |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | mix | FREEZE | LFO phase |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
