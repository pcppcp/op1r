---
layout: manual
title: "grids"
section: sequencers
order: 4
---

# grids

<img class="shot" src="../images/seq_grids.png" alt="grids">
<p class="cap">The map (left, X / Y cross-hair) and this bar's pattern for each part.</p>

A port of **Mutable Instruments Grids** (Emilie Gillet): drum patterns from a map of real grooves. Moving through the
map morphs between them; fill sets how busy each part is.

| Encoder | Turn | Press | Shift + turn |
|---|---|---|---|
| <span class="k b">blue</span> | X position on the map | | swing |
| <span class="k g">green</span> | Y position | | step: 1/16 or 1/32 |
| <span class="k w">white</span> | fill of the selected part | next part (BD → SD → HH) | the part's pad / note |
| <span class="k r">red</span> | chaos | play / stop | accent amount |

Drum mode plays pads; synth mode plays the keys held on the grids page (lowest → BD, middle → SD, highest → HH).
MIDI START restarts it at step 1.
