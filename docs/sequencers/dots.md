---
layout: manual
title: "dots"
section: sequencers
order: 2
---

# dots

<img class="shot" src="../images/c/dots_full.png" alt="dots">
<p class="cap">Four rows of 16 dots per slot (up to 64 steps); green = a trigger.</p>

**Six step-sequencer slots** playing at the same time, each up to 64 steps (four rows of 16). A step is empty or a
trigger with its own note and level, plus parameters: gate, ratchet, chance, condition, nudge, ramp and parameter
locks.

## Playing

| Control | Action |
|---|---|
| <span class="k b">blue</span> | move the cursor |
| Shift + <span class="k w">white</span> | select the slot |
| <span class="k r">red</span> | right: start, left: stop the slot |
| Shift + <span class="k r">red</span> / Shift + C# | start / stop all |
| REC | record on / off |
| press <span class="k r">red</span> | record type: **REC** (step) or **LIVE** |

**Step recording (REC):** a key puts a trigger with that note at the cursor and moves on. Red sets the trigger's
level, Shift + blue erases while moving, green changes the length, Shift + green fills to the next full row copying
the row above.

**Live recording (LIVE):** while the slot runs, keys are recorded at the playhead, quantised, with the gate taken
from how long you hold.

<img class="shot" src="../images/c/dots_rec.png" alt="dots recording">

## Trigger parameters

In record mode press <span class="k w">white</span> to choose a parameter, turn <span class="k w">white</span> to set it for the trigger at the cursor:

| parameter | values |
|---|---|
| gate | 5 – 100 % of the step, or TIE (held to the next note) |
| ratch | 1 – 8 repeats inside the step |
| chance | 0 – 100 % |
| cond | ALL or a:b: play only in loop a of every b |
| nudge | up to half a step early / late |
| ramp | ratchet level OFF / UP / DN |
| FX1 – FX4 | lock FX knob 1 – 4 to a value for this step |
| SY1 – SY4 | lock synth engine knob 1 – 4 (synth mode) |

**Lock triggers:** press <span class="k b">blue</span> in record mode on an empty step for a trigger without a note (a hollow square): it only
sets locks. A key on it adds a note.

<img class="shot" src="../images/c/dots_lock.png" alt="dots locks">

Mutes (Shift + G … E, D# all), 4 patterns (Shift + F G A B) and lift / drop / scissors work as on euclid.

## Example: a filter that opens on the last beat

Dots in synth mode, 16 steps of a bass line. On step 13 set **FX1** (or SY2 for the engine's cutoff) to 90 %, with
gate TIE: the knob jumps open on the last beat and falls back on the next trigger.
