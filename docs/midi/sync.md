---
layout: manual
title: "MIDI sync and pulse clock"
section: midi
order: 3
---

# MIDI sync and pulse clock in

## MIDI sync

With tempo sync = MIDI in, on **MIDI START** the stock pattern sequencer, dots and euclid restart so their first
step falls on the master's downbeat (also after a pause); notes then follow the external clock within about 1 ms.

## Pulse clock in

<img class="shot" src="../images/c/pulse_page.png" alt="pulse sync page">
<p class="cap">Tempo page + T2 while following: the tempo from the pulses, a square per pulse, the beat, the level against the trigger.</p>

<img class="shot" src="../images/c/pulse_waiting.png" alt="pulse sync waiting">
<p class="cap">Waiting for pulses (PPQ 24, manual start, falling edge, level 3).</p>

Follow an analog or modular clock on the **input jack**. On the tempo page set green to a follow mode (SYNC, or PO
SYNC), and **<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + white** to the pulses per quarter note: 1, 2, 4, 24 or 48. `PPQ 4` appears above the sync box with
a dot per detected pulse. The first pulse starts the OP-1 like MIDI start; two beats without pulses stop it.

Tempo page <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> is the pulse page: <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> rate, <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> start auto / manual, <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> edge rise / fall, <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> level auto / 1 – 6;
**<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + red** listens on both channels or only left / right (then the other stays the input's audio). Use an
attenuator for 5 – 10 V modular clocks.
