---
layout: manual
title: "pond"
section: lfos
order: 2
---

# pond LFO

<img class="shot" src="../images/c/pond.png" alt="pond LFO">
<p class="cap">The trail of the system, each dot in the colour of the species that led; four population bars.</p>

**Four species competing for one pond**, a chaotic Lotka–Volterra system. Each species is an output with its own
amount and target. At low chaos it is a gentle regular swing; at full chaos the populations boom and crash
irregularly, never repeating.

| Encoder | Turn | Shift |
|---|---|---|
| <span class="k b">blue</span> | speed | free / sync |
| <span class="k g">green</span> | chaos: regular … irregular booms | retrigger at note-on |
| <span class="k w">white</span> | amount of the selected species | |
| <span class="k r">red</span> | target of the selected species | |

Press an encoder to select species 1 – 4.
