# Tape

[op1r manual](index.md) · [Install and update](install.md) · [Synth engines](synths.md) · [Effects](effects.md) · [LFOs](lfos.md) · [Sequencers](sequencers.md) · [Drums and samplers](drums.md) · [Tape](tape.md) · [Mixer and audio](mixer.md) · [MIDI and sync](midi.md) · [Keyboard, clock pages and tools](system.md) · [Plugin files](plugins.md) · [Screens](screens.md)

The stock tape (JESPER / OP1) and STEFAN, the second tape machine.

- **punch in / out at markers**: hold **tape** and press **REC** to arm punch mode (markers turn red, `[o]` around
  the record circle). While playing, forward or in reverse, the next marker starts recording, the one after stops
  it, then punch mode turns off. PLAY while punched in: 1st press ends punch mode (recording continues), 2nd press
  stops recording. STOP stops; armed and stopped, STOP disarms. Tape + REC again cancels

- **count-in**: with the tape stopped, hold **REC** and press **metronome**: 4 / 8 / 16 metronome clicks, then
  recording starts on the next beat and runs until STOP (REC can be released). STOP or REC + metronome again cancels.
  Audible even with the metronome level at 0. The number of beats is set on the settings page: clock / card + **T3**

- **metronome accent**: beat 1 of each 4/4 bar clicks an octave higher (bars follow the tape; after a count-in
  they start where the recording started)

- **tape markers**: on the tape screen, press **red** to set a marker at the cursor, **Shift + red** press removes the
  marker under the cursor, **Shift + red** turn jumps to the next / previous marker (wraps around; works while
  playing). Up to 32 markers, shown as green ticks above the tracks, saved

- **easy bounce** (by Anthony Berg): lift all four tracks between the loop points (Shift + lift), select a track,
  **Shift + drop**: the four tracks are summed and dropped on that track at the playhead

- **tape clip editor** (tape screen: hold **TAPE** + **scissors**): the clip under the selected track's playhead,
  streamed from the tape (long clips work), the tape stops. **Blue** / **green** select, **white** zooms, **red**
  scrubs (heard), **PLAY** plays the selection (again: pause), **STOP** back to the blue marker, **◄ / ►** jump to the
  previous / next peak (**Shift**: the last moved marker). **T1** trim, **T2** cut (leaves silence), **T3**
  normalize, **T4** fade (in / out / both, linear / power / log, heard while you set it); with **Shift**: zero,
  reverse, gain, DC. **Scissors** undoes the last edit; **lift** / **drop** copy / paste; **REC** saves the selection
  (up to 6 s) as a sampler preset (name it: blue letter, blue press inserts, green cursor, Shift + green deletes),
  found under **sampler** in Shift + T1. **TAPE** goes back to the tape

- **clip library** (tape screen): **TAPE + s2** saves the clip under the playhead (up to 90 s) under a name,
  **TAPE + s3** opens the library (blue chooses, **PLAY** previews, **T1** loads it into the clipboard, **T2** renames,
  **T4** deletes), **TAPE + s1** loads the clip loaded last again. A loaded clip is placed with **drop**, as a lifted
  one. Clips are kept on the OP-1 across projects

- **second tape machine STEFAN** (settings page: clock / card + **T3**, white **TAPE**: **JESPER/OP1** = the stock
  tape, **STEFAN** = four independent tracks). Each track has its own playhead, speed (white: ratios 1:4 … 4:1,
  Shift: fine), direction (**Shift + s5**), loop (**s1** in, **s2** out, **s3** on / off, **Shift + s3** = the clip
  under the playhead), mute (**Shift + T**) and its own stop / start (**Shift + STOP** / **Shift + PLAY**: the
  track's playhead stands, the others play on). The time shows as m:ss:ms. **T1–T4** select the active track: it records, scrubs (◄ / ►, Shift:
  bar jumps), takes markers (red; **Shift + red** turn jumps, wrapping) and lift / drop / scissors. Recording follows
  the active track's speed and loop; STOP while stopped returns the active track to its loop in. The tracks feed
  the mixer (levels, pan, meters), the FX2 aux sends and the USB track outputs. Positions, loops, speeds and mutes
  and stopped tracks are kept across power cycles. Same tape data as the stock machine: switch at any time

- STEFAN: **Shift + scissors** joins the two touching clips at the playhead (shown green while Shift is held),
  **Shift + s1** / **s2** jump to the start / end of the clip under the playhead

- **Chop And Punch** (tool plugin `chopunch`, by lessavyfav, 0.25): on the tape screen or the mixer, with the tape
  playing, tap **key 6** (the tape's chop key; hold it for momentary) and the keyboard plays the tape. Tap key 6 again
  to let go: the tape lands where it would have been. Off while STEFAN is on and while TAPE is held (TAPE + s3 is the
  clip library)
  - **chop juggler**: the bottom 16 keys (low F … G#) are chops of the bar under the head; hold several and they play
    one chop a step in the order pressed. Top keys: A 1/8, A# **Back** (held: backwards), B 1/4, C 8T, C# **Up**,
    D 4T, D# **Down** (sorted order), E **Latch** (let-go chops keep playing). With chops held, **orange** sets their
    width (first part … whole … last part)
  - **punch-in effects**: tap **Shift** for FX mode: 19 effects on the keys from low F (Record, Gate, Trem, Fade, Sway,
    filters, Thick, Thin, Wah, Mouth, Phase, Comb, Wobble, Ring, Pitch, Crunch, Grit, Bounce, Ghost, Echo); two at once
    (the last two held, in series). The top 4 keys are tracks 1–4: held, Gate, Trem, Fade and Sway work on those
    tracks only. **Orange** sets the newest effect's value, a push resets it
  - **Record** (low F in FX mode): held, it writes the effects, tracks and orange turns you play into a loop of 1–4
    bars that plays back in both modes
  - full manual: [lessavyfav/chop-and-punch](https://github.com/lessavyfav/chop-and-punch) (GPL-3.0)

---

Something wrong or missing? [Open an issue](https://github.com/pcppcp/op1r/issues).
