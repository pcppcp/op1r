---
layout: manual
title: "Parameter locks (PLK)"
section: sequencers
order: 8
---

# Parameter-lock recording (PLK)

<img class="shot" src="../images/c/plk.png" alt="PLK page">
<p class="cap">The lanes of recorded knob movements over one clip.</p>

On the euclid, dots, chord and grids pages **T2** opens PLK (T1 goes back). **REC** records every knob turn of the
instrument's engine and FX (any page, also MIDI CC) for one pass of the clip and plays it back in a loop; only the
knobs you turned are replaced.

| Control | Action |
|---|---|
| <span class="k g">green</span> | clip length 1/4 – 16 bars |
| <span class="k w">white</span> | track lock: off, t1 – t6 (restart with that slot's every loop), s1 – s6 (restart when it starts) |
| <span class="k b">blue</span> / <span class="k r">red</span> | select a knob / turn its value |
| press <span class="k r">red</span> | recording starts at the clip start (sync) or at once (free) |
| CUT | clear the lane (Shift: all) |
| STOP / PLAY | stop the locks and restore the knobs / restart them |

## Example

Dots bass line, PLK on T2, length 2 bars, REC, then turn the engine's cutoff up and down for two bars. The sweep now
repeats with the pattern; play the resonance on top live.
