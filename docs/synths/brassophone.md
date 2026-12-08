---
layout: manual
title: "brassophone"
section: synths
order: 6
---

# brassophone

<img class="shot" src="../images/p/brassophone.png" alt="brassophone screen">
<p class="cap">A Dr. Seuss horn: mutes, slide, balloon and spinner move with the knobs. (host render; on the OP-1 the text is in its own font)</p>

**Brass from a phase-warped sine whose timbre and pitch follow the envelope.**

Synth engine · by nvmsocool · plugin file `brassophone.op1p`

## How it works

A sine is morphed towards a spread waveform as the note swells: the envelope sweeps the morph from the start
point by the sweep amount, so attacks brighten like a real horn. Vibrato fades in on held notes.

## Controls

| Encoder | Turn |
|---|---|
| <span class="k b">blue</span> | start: where the timbre sweep starts |
| <span class="k g">green</span> | sweep: how far the envelope pushes it |
| <span class="k w">white</span> | vibrato depth |
| <span class="k r">red</span> | vibrato rate |
