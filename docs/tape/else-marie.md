---
layout: manual
title: "ELSE-MARIE"
section: tape
order: 8
---

# ELSE-MARIE: 12 loop slots

<img class="shot" src="../images/c/else_marie_tm2.png" alt="ELSE-MARIE slots">
<p class="cap">T1 slots on the OP-1 (an empty tape): slots 1 – 12, slot 1 selected; channel and sync on top.</p>

Settings page (clock + **T3**), white **TAPE**: **ELSE-MARIE**. The tape becomes **12 slots of up to 2:00**, three on
each track (slots 1 – 3 on track 1 at 0:00, 2:00, 4:00, … 10 – 12 on track 4). Each slot loops its recording into one
of the four mixer channels, whatever the transport does: a clip launcher on the tape. The audio is ordinary tape
audio, so it stays when you switch back to the stock tape.

## Starting, stopping, recording

| Keys | Action |
|---|---|
| PLAY / STOP | start / stop the selected slot now (STOP: its release) |
| Shift + PLAY / STOP | at the next bar |
| tape + PLAY / STOP | all slots now |
| REC held | armed: a key or PLAY starts the take; REC or STOP ends it, PLAY ends it and plays the slot |
| REC on a playing slot | overdub along its playback |
| lift / drop | the slot into the clipboard and empty it / the clipboard onto the slot |
| ◄ / ► | the selected slot's playhead by 1/16 of its length |

A slot's number is white while it plays and blinks while a start, stop or take waits for the bar.

## The keyboard: input mode and perform mode

**Red push** on T1 switches the keyboard between two modes; the header shows **i** or **p**.

**Input mode (i)**: the keyboard plays the instrument as usual (to record it into a slot). **Shift + a white key**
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

- A **white key** starts its slot, or stops it if it plays. With the slot's **sync** on (white push on T1) the start or
  stop waits for the next bar, so slots fall in time; otherwise it is immediate.
- **Shift + a white key** selects the slot without starting it (to edit its pages).
- Black keys do nothing in perform mode.

*Example:* record a drum loop in slot 1, a bass in slot 4 and variations in slots 2 and 5, all with sync on. Switch
to perform mode and play the white keys like pads: F and B together, then G instead of F at the next bar.

## Pages

| Page | <span class="k b">blue</span> | <span class="k g">green</span> | <span class="k w">white</span> | <span class="k r">red</span> |
|---|---|---|---|---|
| T1 slots | channel | level | record length (free, 1/4 … 16 bars) | input level |
| T2 envelope | attack | decay | sustain | release |
| T3 play | pitch ±24 (Shift: pan) | forward / reverse | loop / once / ping-pong | tape (speed with it) / stretch (length kept) |
| T4 LFOs | rate | amount | wave | target: level, pan, pitch, speed |

On T1 white push toggles the slot's sync, red push the keyboard mode. On T4 a push selects one of the slot's four
LFOs; Shift: blue sync / free, green run / restart / one shot.

<img class="shot" src="../images/c/else_marie_tm2b.png" alt="T2 envelope">
<p class="cap">T2: the slot's envelope.</p>

<img class="shot" src="../images/c/else_marie_tm2c.png" alt="T3 play">
<p class="cap">T3: pitch / pan, direction, mode, pitch type.</p>

<img class="shot" src="../images/c/else_marie_tm2d.png" alt="T4 LFOs">
<p class="cap">T4: four LFOs per slot.</p>
