---
layout: manual
title: "pitch delay"
section: effects
order: 12
---

# pitch delay

<img class="shot" src="../images/p/pitch_delay.png" alt="pitch delay screen">
<p class="cap">pitch delay. (host render; on the OP-1 the text is in its own font)</p>

**Repeats pitch-shifted by 0 … +12 semitones or just intervals.**

Effect · by ESC_CODE (after SoundHack +pitchdelay) · plugin file `pitch_delay.op1p`

## How it works

Two crossfaded heads shift each repeat; feedback stacks the shifts into rising arpeggios.

## Controls

| Encoder | Turn | Press, then turn (page 2) | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn |
|---|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | time 1 ms … 1 s; turned further: tempo sync 1/32 … 2/1 | – | – |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | feedback 0 … 200 % | – | – |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | pitch 0 … +12 and just intervals | octave −3 … +3 | – |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | mix | – | loop depth |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
