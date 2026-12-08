---
layout: manual
title: "Clip editor"
section: tape
order: 4
---

# Tape clip editor

<img class="shot" src="../images/c/clip_editor.png" alt="clip editor">
<p class="cap">The clip's waveform, the selection between the blue and green markers, the tools on T1 – T4.</p>

On the tape screen hold **TAPE** and press **scissors**: the clip under the selected track's playhead opens. It is
streamed from the tape, so long clips work; the tape stops.

| Control | Action |
|---|---|
| <span class="k b">blue</span> / <span class="k g">green</span> | selection start / end |
| <span class="k w">white</span> | zoom |
| <span class="k r">red</span> | scrub (heard) |
| PLAY | play the selection (again: pause) |
| STOP | back to the blue marker |
| ◄ / ► | previous / next peak (Shift: move the last moved marker) |
| T1 | trim |
| T2 | cut (leaves silence) |
| T3 | normalize |
| T4 | fade: in / out / both, linear / power / log (heard while you set it) |
| Shift + T1 – T4 | zero, reverse, gain, DC |
| scissors | undo the last edit |
| lift / drop | copy / paste |
| REC | save the selection (up to 6 s) as a sampler preset |
| TAPE | back to the tape |

<img class="shot" src="../images/c/clip_editor_fade.png" alt="fade">

Saving as a sampler preset asks for a name (blue picks a letter, blue press inserts, green moves the cursor, Shift +
green deletes); it appears under **sampler** in Shift + T1.

## Example: tighten a vocal take

Record the take, put the playhead on it, TAPE + scissors. Move blue to just before the first word (◄ / ► jump between
peaks), green after the last, **T1** trim. Select the breath before a phrase and **T2** cut it. **T4** with a short
power fade-out on the tail. **TAPE** returns.
