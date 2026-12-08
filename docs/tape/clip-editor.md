---
layout: manual
title: "Clip editor"
section: tape
order: 4
---

# Tape clip editor

<img class="shot" src="../images/c/clip_editor.png" alt="clip editor">
<p class="cap">A selection: blue and green markers, the red scrub head; the clip's start and end time and the selection length on top, the tools on T1 – T4.</p>

On the tape screen hold <img class="key" src="{{ '/docs/images/keys/tape.png' | relative_url }}" alt="TAPE" title="TAPE"> and press <img class="key" src="{{ '/docs/images/keys/scissors.png' | relative_url }}" alt="scissors" title="scissors">: the clip under the selected track's playhead opens. It is
streamed from the tape, so long clips work; the tape stops.

| Control | Action |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> / <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | selection start / end |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | zoom |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | scrub (heard) |
| <img class="key" src="{{ '/docs/images/keys/PLAY.png' | relative_url }}" alt="PLAY" title="PLAY"> | play the selection (again: pause) |
| <img class="key" src="{{ '/docs/images/keys/STOP.png' | relative_url }}" alt="STOP" title="STOP"> | back to the blue marker |
| <img class="key" src="{{ '/docs/images/keys/left.png' | relative_url }}" alt="◄" title="◄"> / <img class="key" src="{{ '/docs/images/keys/right.png' | relative_url }}" alt="►" title="►"> | previous / next peak (<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">: move the last moved marker) |
| <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> | trim |
| <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> | cut (leaves silence) |
| <img class="key" src="{{ '/docs/images/keys/T3.png' | relative_url }}" alt="T3" title="T3"> | normalize |
| <img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4"> | fade: in / out / both, linear / power / log (heard while you set it) |
| <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> – <img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4"> | zero, reverse, gain, DC |
| <img class="key" src="{{ '/docs/images/keys/scissors.png' | relative_url }}" alt="scissors" title="scissors"> | undo the last edit |
| <img class="key" src="{{ '/docs/images/keys/lift.png' | relative_url }}" alt="lift" title="lift"> / <img class="key" src="{{ '/docs/images/keys/drop.png' | relative_url }}" alt="drop" title="drop"> | copy / paste |
| <img class="key" src="{{ '/docs/images/keys/REC.png' | relative_url }}" alt="REC" title="REC"> | save the selection (up to 6 s) as a sampler preset |
| <img class="key" src="{{ '/docs/images/keys/tape.png' | relative_url }}" alt="TAPE" title="TAPE"> | back to the tape |

<img class="shot" src="../images/c/clip_editor_shift.png" alt="Shift tools">
<p class="cap">Shift held: zero, reverse, gain, DC.</p>

<img class="shot" src="../images/c/clip_editor_fade.png" alt="fade">
<p class="cap">T4 fade: out, 100 %, linear; T1 applies, T4 cancels.</p>

<img class="shot" src="../images/c/clip_editor_cut.png" alt="cut">
<p class="cap">After T2 cut: silence where the selection was.</p>

<img class="shot" src="../images/c/clip_editor_name.png" alt="naming a sample">
<p class="cap">REC: naming the sampler preset (blue picks a letter).</p>

Saving as a sampler preset asks for a name (blue picks a letter, blue press inserts, green moves the cursor, <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> +
green deletes); it appears under **sampler** in <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1">.

## Example: tighten a vocal take

Record the take, put the playhead on it, <img class="key" src="{{ '/docs/images/keys/tape.png' | relative_url }}" alt="TAPE" title="TAPE"> + <img class="key" src="{{ '/docs/images/keys/scissors.png' | relative_url }}" alt="scissors" title="scissors">. Move blue to just before the first word (<img class="key" src="{{ '/docs/images/keys/left.png' | relative_url }}" alt="◄" title="◄"> / <img class="key" src="{{ '/docs/images/keys/right.png' | relative_url }}" alt="►" title="►"> jump between
peaks), green after the last, <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> trim. Select the breath before a phrase and <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> cut it. <img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4"> with a short
power fade-out on the tail. <img class="key" src="{{ '/docs/images/keys/tape.png' | relative_url }}" alt="TAPE" title="TAPE"> returns.
