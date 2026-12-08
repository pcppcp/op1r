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

| Encoder | Turn | Press | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn |
|---|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | X position on the map | | swing |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | Y position | | step: 1/16 or 1/32 |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | fill of the selected part | next part (BD → SD → HH) | the part's pad / note |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | chaos | play / stop | accent amount |

Drum mode plays pads; synth mode plays the keys held on the grids page (lowest → BD, middle → SD, highest → HH).
MIDI START restarts it at step 1.
