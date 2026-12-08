# Sequencers

[op1r manual](index.md) · [Install and update](install.md) · [Synth engines](synths.md) · [Effects](effects.md) · [LFOs](lfos.md) · [Sequencers](sequencers.md) · [Drums and samplers](drums.md) · [Tape](tape.md) · [Mixer and audio](mixer.md) · [MIDI and sync](midi.md) · [Keyboard, clock pages and tools](system.md) · [Plugin files](plugins.md) · [Screens](screens.md)

Sequencer plugins appear in the sequencer list next to the stock ones.

- **euclid** sequencer, an extra sequencer next to the stock ones (pick it in the sequencer list), for synth and drums
  - 6 sequencer slots, each playing one note; **Shift + white** selects the slot, a note key on the euclid screen
    assigns its note, at the octave of that moment
  - blue steps, green pulses, white rotation, red start/stop (**Shift + red**: all slots); press an encoder for
    page 2: rate (1/4 … 1/32, triplets), gate, octave, **level** (note velocity, per slot)
  - the level is always shown as a red bar at the right border (triangle next to the dot while red is on page 2);
    a playing slot shows a red dot in the centre of its ring
  - **Shift + G A B C D E** (the last six white keys) mutes/unmutes slots 1–6, **Shift + D#** mutes/unmutes all;
    a muted slot keeps running (dimmed dots) but plays nothing; works from any screen
  - **Shift + C#** starts all slots at once, or stops them if any is running; works from any screen. Hold **REC**
    (tape armed) while starting and the tape starts recording with the first step
  - **4 patterns** per synth/drum: **Shift + F G A B** (the first four white keys) switches to pattern 1–4
    immediately, from any screen (also the tape view). A pattern holds the notes and settings of all slots incl. mutes;
    which slots are playing stays the same across patterns. The pattern number (P1–P4) is shown bottom left
  - on the euclid screen **lift / drop / scissors** copy / paste / cut the selected slot; with **Shift** the whole
    pattern
  - runs at the OP-1 tempo, plays polyphonically and sends MIDI; slot settings and mutes are saved (slots come
    back stopped)

- **dots** step sequencer (pick it in the sequencer list), for synth and drums
  - 6 slots playing at the same time, each up to 64 steps (4 rows of 16 dots); a step is empty (grey) or a
    trigger (green) with its own note and level
  - **blue** moves the cursor, **Shift + white** selects the slot, **red** starts / stops the slot,
    **Shift + red** (or **Shift + C#**) starts / stops all slots
  - **REC** switches recording on / off, **press red** chooses the type: **REC** (step: a note key puts a trigger at
    the cursor and moves on) or **LIVE** (while the slot runs, keys are recorded at the playhead, quantised, with the
    gate taken from how long the key is held; while stopped LIVE records at the cursor). Keys always sound
  - while recording: red sets the level of the trigger, **Shift + blue** erases while moving, **green** changes the
    length, **Shift + green** extends to the next full row and copies the row above
  - per-trigger parameters (white; press white to choose the parameter): gate (or tie), ratchet 1–8, chance,
    condition (play in loop a of b), nudge (±1/2 step), ratchet level ramp
  - **FX parameter locks**: FX1–FX4 in the same list set knob 1–4 (blue … red) of the instrument's FX for that
    step (`--` = off, the default, or 0–100 %); the knob returns to its own setting after the step's gate (TIE: at the
    slot's next trigger). **Press blue** while recording to put a **lock trigger** (no note, hollow square) on an
    empty step, again to remove it; a key on it adds a note
  - **synth engine locks** (synth mode, by **Anthony Berg**): SY1–SY4 after FX4 lock knob 1–4 of the instrument's
    synth engine the same way (sample start / end knobs are skipped); the info line shows `LK` on a lock trigger
  - mutes (**Shift + G A B C D E**, D# all), 4 patterns (**Shift + F G A B**), lift / drop / scissors copy / paste /
    cut the slot (Shift: whole pattern), all saved

- **parameter-lock recording** (PLK) on the euclid, dots, chord and grids pages: **T2** opens it, **T1** goes back to
  the sequencer. **REC** records every knob turn of the instrument's engine and FX (any page, MIDI CC) for one pass of
  the clip and plays it back in a loop; only the turned knobs are replaced. Header: state, length (**green**, 1/4–16
  bars), track lock (**white**: off, t1–t6 = restart with that slot's every loop, s1–s6 = restart when it starts),
  value of the selected knob (**blue** selects, **red** turns it), **press red**: recording starts at the clip start
  (sync) or at once (free). **CUT** clears the lane (Shift: all), **STOP** stops the locks and restores the knobs,
  PLAY restarts them. Saved. Plugins can declare which knobs to record (`"plock"` in plugin.json)

- **sketchplus** (Sketch+, by lessavyfav): a drawn sequencer after the stock Sketch, any number of lines, an eraser,
  tilt drawing and a non-destructive TIME / PITCH quantizer

- **oracle** (geomantic shield chart as a 16-step chord / drum pattern) and **peal** (English change ringing)
  sequencers, for synth and drums

- **chord** mode (`chord` sequencer plugin): one key plays a chord, on every screen while the sequencer is on.
  Blue chord type (fixed) or stacked from a key and scale (press), green voicing (close, inversions, drop 2, spread;
  press adds the bass note), white strum (off … 1/8 beat; press: up / down / random), red key and scale. In drum
  mode the chord's notes play as pads

- **grids** (`grids` sequencer plugin): a port of Mutable Instruments Grids (Emilie Gillet): drum patterns from a
  map of real grooves. Blue / green move through the map (X / Y), white sets the fill of the selected part (press:
  next part, BD → SD → HH), red adds chaos (press: play / stop); Shift: swing, 1/16 or 1/32 steps, the part's pad
  or note, accent amount. Drum mode plays pads; synth mode plays the keys held on the grids page (or three stored notes); elsewhere the keys play as usual

---

Something wrong or missing? [Open an issue](https://github.com/pcppcp/op1r/issues).
