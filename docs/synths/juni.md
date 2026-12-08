---
layout: manual
title: "juni"
section: synths
order: 15
---

# juni

<img class="shot" src="../images/p/juni.png" alt="juni screen">
<p class="cap">JUNI. (host render; on the OP-1 the text is in its own font)</p>

**A six-voice polysynth in the manner of the early-80s one-DCO polys, chorus included.**

Synth engine · by Hundekraft · plugin file `juni.op1p`

## How it works

One DCO per voice (saw, pulse with PWM, square sub) into a resonant ladder and a high-pass, with the
ensemble chorus built into the voice. <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> is the only envelope, for both amp and filter, as on the originals. Every
knob is a macro: every position should sound good. For the real stereo chorus put the **juni chorus** FX on the
master.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | TONE: cutoff with key tracking | resonance |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | SHAPE: saw + sub, saw, saw + pulse, PWM strings, saw + PWM + sub | HPF |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | SWEEP: envelope on the cutoff (+ resonance) | PWM rate 0.9 … 7 Hz |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | CHORUS: off, I, II, I+II | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
