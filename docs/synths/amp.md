---
layout: manual
title: "amp"
section: synths
order: 2
---

# amp

**An input instrument: plays the mic / line / radio / USB input through a guitar-amp model, with a tuner.**

Synth engine · by Hundekraft (after the OP-1 field's input workflow) · plugin file `amp.op1p`

## How it works

Unlike other engines it has no voices: while it is the current sound it processes the selected input
continuously (the keyboard does not gate it). <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> shows a tuner instead of the envelope ("play one note"), with
blue as the input gain.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | VOL | VOICE: clean, crunch, lead, bass, fuzz |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | COMP | – |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | TONE | – |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | DRIVE | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
