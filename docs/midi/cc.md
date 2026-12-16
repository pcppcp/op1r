---
layout: manual
title: "CC control"
section: midi
order: 1
---

# MIDI CC control

Over USB MIDI, two groups, each on its own channel. Set them on <img class="key" src="{{ '/docs/images/keys/COM.png' | relative_url }}" alt="COM" title="COM"> → OP-1 page, holding <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">: <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> KEYS CH
(default: the OP-1's channel), <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> PARAM CH (default off), <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> FEEDBACK on / off (the OP-1 then sends the same CCs
when you press keys or turn knobs, so a controller or DAW follows).

## Keys (relative)

CC = key code + 5 as in the OP-1's CTRL mode; value ≥ 64 press, <img class="key" src="{{ '/docs/images/keys/left.png' | relative_url }}" alt="◄" title="◄"> 64 release.

| CC | key | CC | key |
|---|---|---|---|
| 5 | <img class="key" src="{{ '/docs/images/keys/help.png' | relative_url }}" alt="help" title="help"> | 26 | sequencer |
| 6 | <img class="key" src="{{ '/docs/images/keys/metronome.png' | relative_url }}" alt="metronome" title="metronome"> | 38 / 39 / 40 | <img class="key" src="{{ '/docs/images/keys/REC.png' | relative_url }}" alt="REC" title="REC"> / <img class="key" src="{{ '/docs/images/keys/PLAY.png' | relative_url }}" alt="PLAY" title="PLAY"> / <img class="key" src="{{ '/docs/images/keys/STOP.png' | relative_url }}" alt="STOP" title="STOP"> |
| 7 – 10 | <img class="key" src="{{ '/docs/images/keys/synth.png' | relative_url }}" alt="synth" title="synth"> / <img class="key" src="{{ '/docs/images/keys/drum.png' | relative_url }}" alt="drum" title="drum"> / <img class="key" src="{{ '/docs/images/keys/tape.png' | relative_url }}" alt="tape" title="tape"> / <img class="key" src="{{ '/docs/images/keys/mixer.png' | relative_url }}" alt="mixer" title="mixer"> | 41 / 42 | <img class="key" src="{{ '/docs/images/keys/left.png' | relative_url }}" alt="left" title="left"> / <img class="key" src="{{ '/docs/images/keys/right.png' | relative_url }}" alt="right" title="right"> |
| 11 – 14 | <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> – <img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4"> | 43 | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> |
| 15 – 17 | <img class="key" src="{{ '/docs/images/keys/lift.png' | relative_url }}" alt="lift" title="lift"> / <img class="key" src="{{ '/docs/images/keys/drop.png' | relative_url }}" alt="drop" title="drop"> / <img class="key" src="{{ '/docs/images/keys/scissors.png' | relative_url }}" alt="scissors" title="scissors"> | 48 / 49 | mic / <img class="key" src="{{ '/docs/images/keys/COM.png' | relative_url }}" alt="COM" title="COM"> |
| 21 – 25, 50 – 52 | keys 1 – 8 | 102 – 105 | encoders blue … red (1 – 63 up, 65 – 127 down) |

## Parameters (absolute, 0 – 127 over the knob's range)

| CC | parameter | CC | parameter |
|---|---|---|---|
| 12 – 15 / 16 – 18 | synth engine / page 2 | 48 – 51 / 52 – 54 | drum FX / page 2 |
| 20 – 23 | synth envelope A D S R | 56 – 59 / 60 – 63 | drum LFO / page 2 |
| 24 – 27 / 28 – 31 | synth LFO / page 2 | 70 – 73 / 74 – 76 | master FX / page 2 |
| 33 – 36 | drum engine of the target pad | 78 – 81 | drum envelope |
| 37 | drum target pad | 102 – 105 / 106 – 109 | track 1 – 4 volume / pan |
| 40 – 43 / 44 – 46 | synth FX / page 2 | 110 – 113 / 114 – 117 | mute / aux send |
| 85 / 86 | scene A / B (0 – 127: scenes 1 – 16) | 118 / 119 | tape input level / scenes crossfader |

A switched-off FX or LFO ignores its CCs.
