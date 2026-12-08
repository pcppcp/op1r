# Keyboard, clock pages and tools

[op1r manual](index.md) · [Install and update](install.md) · [Synth engines](synths.md) · [Effects](effects.md) · [LFOs](lfos.md) · [Sequencers](sequencers.md) · [Drums and samplers](drums.md) · [Tape](tape.md) · [Mixer and audio](mixer.md) · [MIDI and sync](midi.md) · [Keyboard, clock pages and tools](system.md) · [Plugin files](plugins.md) · [Screens](screens.md)

Keyboard, the clock / settings pages and small tools.

- boot screen shows `op1r <version>` under the TE logo; after a crash the error screen adds the op1r version and the
  code addresses on the crashed stack (plugins by name): please include a photo of it in bug reports

- **keyboard velocity**: the OP-1's keys always play at full velocity; set another one on the settings page (clock /
  card + **T3**, green **VELOCITY** 1–127, default 127). Only notes played on the keys change (also what MIDI out
  sends and the MIDI recorder records); sequencers, arpeggio and received MIDI keep theirs

- **scale mode** (clock screen + **T4**): blue root, green scale (major, minor, the church modes, harmonic / melodic
  minor, pentatonics, blues), white mode: **snap** (a key outside the scale plays the scale note below), **white
  keys** (the scale's degrees on the white keys, C = root), **mute** (keys outside the scale are silent). Applies
  to the keyboard and the stock sequencers in synth mode, MIDI out included; not in drum mode, and off while euclid,
  dots, chord, grids or another sequencer plugin is selected (their keys stay their controls)

- **Oblique Strategies cards**: **Shift + help** shows a random card from Brian Eno and Peter Schmidt's *Oblique
  Strategies* in the clock's place; Shift + help again shows the clock, again a new card (the last view is
  remembered). T1 / T2 (monitor, USB out) work from both. Idea and card list from
  [ultralazr/op1-oblique-strategies](https://github.com/ultralazr/op1-oblique-strategies) (code MIT, Martin
  Mairinger; the card texts are Eno / Schmidt's and not covered by that licence)

- **resource monitor**: on the clock screen (**Shift + help**) press **T1** to switch to a page with CPU load,
  audio processing load (both with a peak marker), RAM and disk usage and the MIDI in / out buffer fill; T1 again
  goes back to the clock. The audio bar is split into instruments (green), envelopes (blue), custom FX (white) and
  the rest (grey); the blue knob steps through detail pages (audio split, synth / sampler / drum voices, plugins,
  disk, boot times)

- **randomiser** (`randomiser` tool plugin, by Lewis-Clayton): on a synth page **Shift + drop** makes a random
  variation of the current sound (engine knobs, envelope, FX type and settings, LFO type and settings; the engine
  stays), **Shift + lift** steps back, Shift + drop again steps forward; the original and the 6 newest variations
  are kept per synth slot. A panel shows `random` (forward) or `modnar` (back)

- the hidden **Lander** game is gone (synth + drum + tape + mixer does nothing): frees about 190 KB of memory and
  shortens the start-up

---

Something wrong or missing? [Open an issue](https://github.com/pcppcp/op1r/issues).
