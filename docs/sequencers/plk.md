---
layout: manual
title: "Parameter locks (PLK)"
section: sequencers
order: 8
---

# Parameter-lock recording (PLK)

<img class="shot" src="../images/c/plk.png" alt="PLK page">
<p class="cap">The lanes of recorded knob movements over one clip.</p>

On the euclid, dots, chord and grids pages <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> opens PLK (<img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> goes back). <img class="key" src="{{ '/docs/images/keys/REC.png' | relative_url }}" alt="REC" title="REC"> records every knob turn of the
instrument's engine and FX (any page, also MIDI CC) for one pass of the clip and plays it back in a loop; only the
knobs you turned are replaced.

| Control | Action |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | clip length 1/4 – 16 bars |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | track lock: off, t1 – t6 (restart with that slot's every loop), <img class="key" src="{{ '/docs/images/keys/1.png' | relative_url }}" alt="s1" title="s1"> – <img class="key" src="{{ '/docs/images/keys/6.png' | relative_url }}" alt="s6" title="s6"> (restart when it starts) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> / <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | select a knob / turn its value |
| press <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | recording starts at the clip start (sync) or at once (free) |
| CUT | clear the lane (<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">: all) |
| <img class="key" src="{{ '/docs/images/keys/STOP.png' | relative_url }}" alt="STOP" title="STOP"> / <img class="key" src="{{ '/docs/images/keys/PLAY.png' | relative_url }}" alt="PLAY" title="PLAY"> | stop the locks and restore the knobs / restart them |

## Example

Dots bass line, PLK on <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2">, length 2 bars, <img class="key" src="{{ '/docs/images/keys/REC.png' | relative_url }}" alt="REC" title="REC">, then turn the engine's cutoff up and down for two bars. The sweep now
repeats with the pattern; play the resonance on top live.
