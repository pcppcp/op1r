---
layout: manual
title: "CC control"
section: midi
order: 1
---

# MIDI CC control

Over USB MIDI, two groups, each on its own channel. Set them on COM → OP-1 page, holding **Shift**: <span class="k g">green</span> KEYS CH
(default: the OP-1's channel), <span class="k w">white</span> PARAM CH (default off), <span class="k r">red</span> FEEDBACK on / off (the OP-1 then sends the same CCs
when you press keys or turn knobs, so a controller or DAW follows).

## Keys (relative)

CC = key code + 5 as in the OP-1's CTRL mode; value ≥ 64 press, < 64 release.

| CC | key | CC | key |
|---|---|---|---|
| 5 | help | 26 | sequencer |
| 6 | metronome | 38 / 39 / 40 | REC / PLAY / STOP |
| 7 – 10 | synth / drum / tape / mixer | 41 / 42 | left / right |
| 11 – 14 | T1 – T4 | 43 | Shift |
| 15 – 17 | lift / drop / scissors | 48 / 49 | mic / COM |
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
| | | 118 | tape input level |

A switched-off FX or LFO ignores its CCs.
