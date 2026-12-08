---
layout: manual
title: "blot"
section: synths
order: 5
---

# blot

<img class="shot" src="../images/p/blot.png" alt="blot screen">
<p class="cap">The acid smiley: eyes = cutoff, grin = resonance, drips = decay, a wink on accents. (host render; on the OP-1 the text is in its own font)</p>

**TB-303 style acid bass: saw or square into the 303 ladder with a decaying filter envelope and accent.**

Synth engine · by pcppcp (filter after Open303 by Robin Schmidt; ladder port by Serhii Tonkoshkuryk) · plugin file `blot.op1p`

## How it works

The oscillator goes into the TB-303 mode of Open303's TeeBeeFilter: four stages that load each other and a
feedback high-pass that keeps the bass under the resonance. Every note opens the filter by the envelope amount and
lets it fall at the decay time. **Accent:** notes with velocity 100 or more sweep further, decay faster and play
louder; the OP-1's keys play at full velocity, so set a lower keyboard velocity (settings page) to choose. **Slide:**
the OP-1's mono / legato play mode with portamento.

## Controls

| Encoder | Turn | Shift + turn |
|---|---|---|
| <span class="k b">blue</span> | cutoff, 30 Hz … 15 kHz | waveform, saw … square |
| <span class="k g">green</span> | resonance (squelch) | accent amount |
| <span class="k w">white</span> | envelope mod, 0 … 5 octaves | drive |
| <span class="k r">red</span> | decay, 40 … 640 ms | – |

## Tips

Classic acid: cutoff low, resonance high, envelope mod about half, legato mode with a short portamento; play with the dots sequencer and record cutoff turns with PLK.
