---
layout: manual
title: "bubbler"
section: effects
order: 2
---

# bubbler

<img class="shot" src="../images/p/bubbler.png" alt="bubbler screen">
<p class="cap">bubbler. (host render; on the OP-1 the text is in its own font)</p>

**A granular delay: up to eight grains with their own timing, length, pitch and direction.**

Effect · by ESC_CODE (after SoundHack +bubbler) · plugin file `bubbler.op1p`

## How it works

Grains are read from the delay line through a filtered, saturated feedback loop. Pitch **key** follows the last note you played.

## Controls

| Encoder | Turn | Press, then turn (page 2) | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn |
|---|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | time 30 ms … 1 s | size: grain length | spread |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | feedback 0 … 95 % | pitch −12 … +12, or key | jitter |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | density | filter | size variation |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | mix | – | reverse chance |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
