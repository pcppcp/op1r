---
layout: manual
title: "tape"
section: effects
order: 19
---

# tape

<img class="shot" src="../images/p/tape.png" alt="tape screen">
<p class="cap">The tape echo: heads, tape loop and capstan. (host render; on the OP-1 the text is in its own font)</p>

**A vintage tape echo: speed glides, saturating feedback, wow and flutter, up to three heads.**

Effect · by pcppcp · plugin file `tape.op1p`

## How it works

The input is written on a loop of tape that a play head reads back. Changing the time glides the tape speed,
so repeats bend in pitch as on a real machine. Feedback saturates softly and can self-oscillate safely; age darkens
and saturates each repeat. **Sync:** turn white past the longest time and it steps through tempo divisions (1/16 …
1/2, dotted, triplets); turn back down for free time.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <span class="k b">blue</span> | age: darker, saturated repeats | heads: 1, 2, 3, dotted, swing |
| <span class="k g">green</span> | feedback 0 … ~110 % | mix: dry / wet |
| <span class="k w">white</span> | time 30 ms … 1.45 s, then synced divisions | – |
| <span class="k r">red</span> | wow & flutter | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
