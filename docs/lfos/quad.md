---
layout: manual
title: "quad"
section: lfos
order: 1
---

# quad LFO

<img class="shot" src="../images/c/quad.png" alt="quad LFO">
<p class="cap">One row per LFO: the live output on its lane, frequency, amount, target and type.</p>

**Four LFOs in one LFO slot.** Each has its own rate, amount, waveform and target, so one sound can have a slow
filter sweep, a vibrato and a tremolo at the same time, and one LFO can even modulate another.

## The page

Press an encoder to **select** LFO 1 – 4 (the dot under the row). The encoders then edit the selected LFO:

| Encoder | Turn | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + press |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | frequency: 0.05 – 20 Hz, or a tempo division when synced | mute / unmute that LFO (a short fade) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | amount ±100 % | |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | target (see below) | |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | type (see below) | |

The lane shows the live output: the coloured bar is the amount, the tick moves with the LFO.

### Targets

The synth (or drum) engine's knobs, the envelope's A D S R, the FX knobs, a plugin engine's or FX's page-2 knobs
(shown with `:`), or another LFO's **F**requency, **A**mount or phase **O**ffset. The dot after the symbol has the
colour of the knob or LFO it reaches.

### Types

| type | behaviour |
|---|---|
| VOIC | one LFO per voice, running while the voice plays |
| FREE | one free-running LFO for all voices |
| GATE | per voice, restarts at every note-on |
| MONO | shared, restarts at every note-on |
| SHOT | per voice, one cycle after note-on, then holds |
| RAND | per voice, a new random value at every note |

## The Shift pages

Hold <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">: page 1 is a table of all four LFOs.

<img class="shot" src="../images/c/quad_shift.png" alt="quad Shift table">

| Encoder | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> page 1 |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | phase offset (45° steps; on Lorenz: the chaos R28 … R14, right = higher) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | smoothing (a slew on the output) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | waveform: sine, triangle, ramp up / down, square, sample & hold, Lorenz x / z |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | sync to the tempo (4/1 … 1/32, triplets) or free |

While holding <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">, press <img class="key" src="{{ '/docs/images/keys/left.png' | relative_url }}" alt="◄" title="◄"> or <img class="key" src="{{ '/docs/images/keys/right.png' | relative_url }}" alt="►" title="►"> to switch to **<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> page 2** (and back; the two dots above <img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4"> show which):

<img class="shot" src="../images/c/quad_page2.png" alt="quad Shift page 2">

| Encoder | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> page 2 |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | rate multiplier: /256 … x4 in powers of two; the middle column shows the resulting cycle |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | polarity: − / +− / + (synth and drum LFOs) |

The multiplier works on free and synced LFOs: /256 on a 1 Hz LFO gives a cycle of about 4½ minutes; on a synced
4/1 it gives 1024 bars. Polarity **+** moves the target only upwards from where the knob is, **−** only downwards.

## Examples

- **Filter breath:** LFO 1 → engine knob (cutoff), FREE, 0.3 Hz, amount 40 %. LFO 2 → LFO 1's **A**mount, 0.05 Hz:
  the breathing itself swells and fades.
- **Tremolo + vibrato:** LFO 1 → envelope S (or the FX mix), GATE, synced 1/8. LFO 2 → engine pitch knob, VOIC,
  5 Hz, small amount.
- **A five-minute sweep:** LFO 1 → FX knob, FREE, <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> page 2 multiplier /256, polarity **+**.
