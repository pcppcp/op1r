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
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | cooling: coolant low-pass and cooling rate |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | radiation: noise in the loop, Geiger clicks |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | rods: rods 2, 3, 4 come in one after another |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | heat: loop gain, overdrive, heat source |
