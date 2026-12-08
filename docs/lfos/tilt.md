---
layout: manual
title: "tilt and twist"
section: lfos
order: 4
---

# tilt and twist

<img class="shot" src="../images/c/tilt.png" alt="tilt LFO">
<p class="cap">tilt's main page: the five LFOs A … E drawn together, their spread and rotation.</p>

ESC_CODE's **TILT** and **TWIST** from *One-To-Many* (GPL-3.0): **five LFOs (A … E) moved as one**. One speed drives
them all; **tilt** spreads their rates around the middle one (C), so they drift apart and realign, and **rotate**
spreads their phases. A **mod** source (its own rate or one of the five LFOs) moves tilt and rotate. Each LFO has a
waveform, a depth, an instrument or envelope knob and an FX knob as targets, so one gesture moves up to ten knobs in
related ways. TWIST is the same lanes with a random morph instead of tilt and a fold instead of rotate.

**<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn** steps through the pages: the main page (TILT / TWIST), then one page per LFO (A … E).

## Main page

| Encoder | Turn | Press |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | speed (ms), or a tempo division when synced | ms / sync |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | tilt (twist: random) | switch to its mod depth |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | rotate (twist: fold) | switch to its mod depth |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | mod rate, or which LFO is the mod source | own rate / an LFO |

## LFO pages (A … E)

| Encoder | Turn | Press |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | waveform: sine, tri, square, up, down | |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | depth | |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | instrument / envelope target: a knob (blue … red) or off | instrument / envelope |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | FX target: an FX knob or off | |

<img class="shot" src="../images/c/twist.png" alt="twist LFO">
<p class="cap">twist.</p>
