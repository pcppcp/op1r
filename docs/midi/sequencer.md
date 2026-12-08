---
layout: manual
title: "MIDI sequencer"
section: midi
order: 2
---

# MIDI sequencer

<img class="shot" src="../images/c/midiseq.png" alt="MIDI sequencer">
<p class="cap">Four tracks of notes over the tape's timeline; the selected track in colour.</p>

Opt-in: clock page + <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2">, <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> **MIDI SEQ ON**. Then <img class="key" src="{{ '/docs/images/keys/seq.png' | relative_url }}" alt="SEQ" title="SEQ"> + <img class="key" src="{{ '/docs/images/keys/tape.png' | relative_url }}" alt="TAPE" title="TAPE"> opens a **4-track MIDI recorder** that runs with
the tape (same position, play / stop, loop, markers).

| Control | Action |
|---|---|
| <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> – <img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4"> | select the track (<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">: mute) |
| <img class="key" src="{{ '/docs/images/keys/REC.png' | relative_url }}" alt="REC" title="REC"> held | record the selected track (<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/REC.png' | relative_url }}" alt="REC" title="REC">: latched) |
| <img class="key" src="{{ '/docs/images/keys/REC.png' | relative_url }}" alt="REC" title="REC"> held + <img class="key" src="{{ '/docs/images/keys/metronome.png' | relative_url }}" alt="metronome" title="metronome"> | count-in, then record |
| <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | quantize grid: off, 1/4 … 1/32, 1/8T, 1/16T (applied when a take ends) |
| <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + press <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | quantize the selection |
| press <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | edit the track's input / output |
| turn <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | input: I (keyboard), S (stock sequencers / arpeggio), M1 – M16 (USB MIDI channel); output: I (instrument), S, M1 – M16 |
| <img class="key" src="{{ '/docs/images/keys/scissors.png' | relative_url }}" alt="scissors" title="scissors"> | selection start / end |
| <img class="key" src="{{ '/docs/images/keys/lift.png' | relative_url }}" alt="lift" title="lift"> / <img class="key" src="{{ '/docs/images/keys/drop.png' | relative_url }}" alt="drop" title="drop"> | cut the selection (<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">: all tracks) / paste at the playhead |
| <img class="key" src="{{ '/docs/images/keys/tape.png' | relative_url }}" alt="TAPE" title="TAPE"> | leave |

From stop, <img class="key" src="{{ '/docs/images/keys/REC.png' | relative_url }}" alt="REC" title="REC"> held waits for the first note, which starts the tape. Notes and CCs are saved in one song file.

## Example: drive an external synth

Track 1 input M1 (your MIDI keyboard on channel 1), output M2 (the external synth). Record a part with the tape;
it plays back to the synth in time with the tape every pass, and you can still edit it with lift and drop.
