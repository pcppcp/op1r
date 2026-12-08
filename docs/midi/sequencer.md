---
layout: manual
title: "MIDI sequencer"
section: midi
order: 2
---

# MIDI sequencer

<img class="shot" src="../images/c/midiseq.png" alt="MIDI sequencer">
<p class="cap">Four tracks of notes over the tape's timeline; the selected track in colour.</p>

Opt-in: clock page + **T2**, <span class="k g">green</span> **MIDI SEQ ON**. Then **SEQ + TAPE** opens a **4-track MIDI recorder** that runs with
the tape (same position, play / stop, loop, markers).

| Control | Action |
|---|---|
| T1 – T4 | select the track (Shift: mute) |
| REC held | record the selected track (Shift + REC: latched) |
| REC held + metronome | count-in, then record |
| Shift + turn <span class="k b">blue</span> | quantize grid: off, 1/4 … 1/32, 1/8T, 1/16T (applied when a take ends) |
| Shift + press <span class="k b">blue</span> | quantize the selection |
| press <span class="k w">white</span> | edit the track's input / output |
| turn <span class="k w">white</span> | input: I (keyboard), S (stock sequencers / arpeggio), M1 – M16 (USB MIDI channel); output: I (instrument), S, M1 – M16 |
| scissors | selection start / end |
| lift / drop | cut the selection (Shift: all tracks) / paste at the playhead |
| TAPE | leave |

From stop, REC held waits for the first note, which starts the tape. Notes and CCs are saved in one song file.

## Example: drive an external synth

Track 1 input M1 (your MIDI keyboard on channel 1), output M2 (the external synth). Record a part with the tape;
it plays back to the synth in time with the tape every pass, and you can still edit it with lift and drop.
