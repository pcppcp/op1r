---
layout: manual
title: "ELSE-MARIE"
section: tape
order: 8
---

# ELSE-MARIE: 12 loop slots

<img class="shot" src="../images/c/else_marie_tm2.png" alt="ELSE-MARIE slots">
<p class="cap">T1 slots on the OP-1 (an empty tape): slots 1 – 12, slot 1 selected; channel and sync on top.</p>

Settings page (clock + <img class="key" src="{{ '/docs/images/keys/T3.png' | relative_url }}" alt="T3" title="T3">), white <img class="key" src="{{ '/docs/images/keys/tape.png' | relative_url }}" alt="TAPE" title="TAPE">: **ELSE-MARIE**. The tape becomes **12 slots of up to 2:00**, three on
each track (slots 1 – 3 on track 1 at 0:00, 2:00, 4:00, … 10 – 12 on track 4). Each slot loops its recording into one
of the four mixer channels, whatever the transport does: a clip launcher on the tape. The audio is ordinary tape
audio, so it stays when you switch back to the stock tape.

## Starting, stopping, recording

| Keys | Action |
|---|---|
| <img class="key" src="{{ '/docs/images/keys/PLAY.png' | relative_url }}" alt="PLAY" title="PLAY"> / <img class="key" src="{{ '/docs/images/keys/STOP.png' | relative_url }}" alt="STOP" title="STOP"> | start / stop the selected slot now (<img class="key" src="{{ '/docs/images/keys/STOP.png' | relative_url }}" alt="STOP" title="STOP">: its release) |
| <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/PLAY.png' | relative_url }}" alt="PLAY" title="PLAY"> / <img class="key" src="{{ '/docs/images/keys/STOP.png' | relative_url }}" alt="STOP" title="STOP"> | at the next bar |
| <img class="key" src="{{ '/docs/images/keys/tape.png' | relative_url }}" alt="tape" title="tape"> + <img class="key" src="{{ '/docs/images/keys/PLAY.png' | relative_url }}" alt="PLAY" title="PLAY"> / <img class="key" src="{{ '/docs/images/keys/STOP.png' | relative_url }}" alt="STOP" title="STOP"> | all slots now |
| <img class="key" src="{{ '/docs/images/keys/REC.png' | relative_url }}" alt="REC" title="REC"> held | armed: a key or <img class="key" src="{{ '/docs/images/keys/PLAY.png' | relative_url }}" alt="PLAY" title="PLAY"> starts the take; <img class="key" src="{{ '/docs/images/keys/REC.png' | relative_url }}" alt="REC" title="REC"> or <img class="key" src="{{ '/docs/images/keys/STOP.png' | relative_url }}" alt="STOP" title="STOP"> ends it, <img class="key" src="{{ '/docs/images/keys/PLAY.png' | relative_url }}" alt="PLAY" title="PLAY"> ends it and plays the slot |
| <img class="key" src="{{ '/docs/images/keys/REC.png' | relative_url }}" alt="REC" title="REC"> on a playing slot | overdub along its playback |
| <img class="key" src="{{ '/docs/images/keys/lift.png' | relative_url }}" alt="lift" title="lift"> / <img class="key" src="{{ '/docs/images/keys/drop.png' | relative_url }}" alt="drop" title="drop"> | the slot into the clipboard and empty it / the clipboard onto the slot |
| <img class="key" src="{{ '/docs/images/keys/left.png' | relative_url }}" alt="◄" title="◄"> / <img class="key" src="{{ '/docs/images/keys/right.png' | relative_url }}" alt="►" title="►"> | the selected slot's playhead by 1/16 of its length |

A slot's number is white while it plays and blinks while a start, stop or take waits for the bar.

## The keyboard: input mode and perform mode

**Red push** on <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> switches the keyboard between two modes; the header shows **i** or **p**.

**Input mode (i)**: the keyboard plays the instrument as usual (to record it into a slot). **<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + a white key**
selects a slot: the first 12 white keys from low F are slots 1 – 12.

**Perform mode (p)**: the keyboard launches slots and plays no notes.

| Key | Slot | Key | Slot |
|---|---|---|---|
| low F | 1 | E | 7 |
| G | 2 | second F | 8 |
| A | 3 | G | 9 |
| B | 4 | A | 10 |
| C | 5 | B | 11 |
| D | 6 | C | 12 |

- A **white key** starts its slot, or stops it if it plays. With the slot's **sync** on (white push on <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1">) the start or
  stop waits for the next bar, so slots fall in time; otherwise it is immediate.
- **<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + a white key** selects the slot without starting it (to edit its pages).
- Black keys do nothing in perform mode.

*Example:* record a drum loop in slot 1, a bass in slot 4 and variations in slots 2 and 5, all with sync on. Switch
to perform mode and play the white keys like pads: F and B together, then G instead of F at the next bar.

## Pages

| Page | <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> |
|---|---|---|---|---|
| <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> slots | channel | level | record length (free, 1/4 … 16 bars) | input level |
| <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> envelope | attack | decay | sustain | release |
| <img class="key" src="{{ '/docs/images/keys/T3.png' | relative_url }}" alt="T3" title="T3"> play | pitch ±24 (<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">: pan) | forward / reverse | loop / once / ping-pong | tape (speed with it) / stretch (length kept) |
| <img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4"> LFOs | rate | amount | wave | target: level, pan, pitch, speed |

On <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> white push toggles the slot's sync, red push the keyboard mode. On <img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4"> a push selects one of the slot's four
LFOs; <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">: blue sync / free, green run / restart / one shot.

<img class="shot" src="../images/c/else_marie_tm2b.png" alt="T2 envelope">
<p class="cap">T2: the slot's envelope.</p>

<img class="shot" src="../images/c/else_marie_tm2c.png" alt="T3 play">
<p class="cap">T3: pitch / pan, direction, mode, pitch type.</p>

<img class="shot" src="../images/c/else_marie_tm2d.png" alt="T4 LFOs">
<p class="cap">T4: four LFOs per slot.</p>
