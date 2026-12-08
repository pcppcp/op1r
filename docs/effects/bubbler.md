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

| Encoder | Turn | Press, then turn (page 2) | Shift + turn |
|---|---|---|---|
| <span class="k b">blue</span> | time 30 ms … 1 s | size: grain length | spread |
| <span class="k g">green</span> | feedback 0 … 95 % | pitch −12 … +12, or key | jitter |
| <span class="k w">white</span> | density | filter | size variation |
| <span class="k r">red</span> | mix | – | reverse chance |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
