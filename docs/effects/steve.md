---
layout: manual
title: "steve"
section: effects
order: 17
---

# steve

<img class="shot" src="../images/p/steve.png" alt="steve screen">
<p class="cap">Four copies drifting apart, one rabbit each. (host render; on the OP-1 the text is in its own font)</p>

**Steve Reich's phase process: copies of a loop drift apart (It's Gonna Rain) or step and lock (Piano Phase).**

Effect · by pcppcp · plugin file `steve.op1p`

## How it works

White press captures a loop; 2 to 4 copies play it. In drift mode one copy runs slightly faster; in step mode
(page 2 transition) it moves one unit at a time and holds. Stereo on the master: A left, B right.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | drift −2 … +2 % (or the step unit) | transition: drift, or steps at 0.1 … 5 % |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | loop length: free 10 ms … or synced ¼ beat … 2 bars | loops held on each unit |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | copies 2 … 4 | capture (<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + press: back to unison) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | dry / wet | freeze |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
