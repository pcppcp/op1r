---
layout: manual
title: "reactor"
section: synths
order: 22
---

# reactor

<img class="shot" src="../images/p/reactor.png" alt="reactor screen">
<p class="cap">The reactor. (host render; on the OP-1 the text is in its own font)</p>

**Four sine "rods" in a feedback loop: push the heat and the core goes critical.**

Synth engine · by Hundekraft · plugin file `reactor.op1p`

## How it works

Four sines (ratios 1, 2, 3, 5) modulate each other in a chain; the output goes back through a "coolant"
low-pass into every rod. Each voice keeps a core temperature: heat, the rods, velocity and how long you hold raise
it, cooling lowers it. Past critical the loop gain and the overdrive jump, still in tune. Geiger clicks rise with the
temperature.

## Controls

| Encoder | Turn |
|---|---|
| <span class="k b">blue</span> | cooling: coolant low-pass and cooling rate |
| <span class="k g">green</span> | radiation: noise in the loop, Geiger clicks |
| <span class="k w">white</span> | rods: rods 2, 3, 4 come in one after another |
| <span class="k r">red</span> | heat: loop gain, overdrive, heat source |
