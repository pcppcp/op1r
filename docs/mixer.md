# Mixer and audio

[op1r manual](index.md) · [Install and update](install.md) · [Synth engines](synths.md) · [Effects](effects.md) · [LFOs](lfos.md) · [Sequencers](sequencers.md) · [Drums and samplers](drums.md) · [Tape](tape.md) · [Mixer and audio](mixer.md) · [MIDI and sync](midi.md) · [Keyboard, clock pages and tools](system.md) · [Plugin files](plugins.md) · [Screens](screens.md)

Master FX routing, aux sends and USB audio.

- **FX2 routing** (Shift + mixer, **T2**; T1 = the stock overview): blue chooses what the master FX processes,
  **master** (stock), **instrument** (only the live synth / drum: the rest of the mix stays dry) or **aux** (the
  tape tracks' sends); green chooses where it goes, **stereo master** (not recorded) or **mono tape** (recorded on
  the selected track; in aux mode that track's own send is muted). With aux on, mixer T1 shows a send knob under
  each pan knob and smaller volume numbers: **press an encoder** to switch that track between aux (default) and
  pan, **Shift + turn** sets the selected one. Sends follow the track's volume and mute. Works with every master FX
  (stock and plugin); no extra CPU while the source is master

- **USB track outs**: the OP-1 shows up as a 6-channel USB audio input (24 bit, 44.1 kHz): main L/R on channels
  1–2, tape tracks 1–4 on channels 3–6 (pre-fader, following tape speed and reverse). Clock screen + **T2**: the blue
  knob switches between **MASTER** (track channels silent, saves 5–7 % CPU; default) and **MASTER + TRACKS**; the
  setting is saved. Tested on Linux and macOS (Windows untested: if the OP-1 still shows 2 channels, remove the old
  OP-1 device entry once)

---

Something wrong or missing? [Open an issue](https://github.com/pcppcp/op1r/issues).
