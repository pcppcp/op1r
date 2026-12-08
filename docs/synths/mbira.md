---
layout: manual
title: "mbira"
section: synths
order: 16
---

# mbira

<img class="shot" src="../images/p/mbira.png" alt="mbira screen">
<p class="cap">The thumb piano. (host render; on the OP-1 the text is in its own font)</p>

**A thumb piano: steel tines plucked into a wooden box, with optional bottle-cap buzz.**

Synth engine · by Hundekraft · plugin file `mbira.op1p`

## How it works

Modal synthesis: each note is four decaying sine partials of a tine plus a click, through a box resonance.
The tine material changes the partial ratios from wood to steel to glass; the buzz is caps rattling against the tine
while it swings wide.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | STRIKE: soft thumb … hard nail | RING: 1.6 … 8 s |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | TINE: wood … steel … glass | DOUBLE: a second tine up to 12 cents sharp |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | BOX: box resonance and thump | WAH: a hand over the sound hole |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | BUZZ: bottle caps | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
