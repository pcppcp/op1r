# Drums and samplers

[op1r manual](index.md) · [Install and update](install.md) · [Synth engines](synths.md) · [Effects](effects.md) · [LFOs](lfos.md) · [Sequencers](sequencers.md) · [Drums and samplers](drums.md) · [Tape](tape.md) · [Mixer and audio](mixer.md) · [MIDI and sync](midi.md) · [Keyboard, clock pages and tools](system.md) · [Plugin files](plugins.md) · [Screens](screens.md)

Sample editing, drum and sampler types.

- **sample editor** (synth sampler): on the sampler page hold **synth** and press **scissors**. Blue / green move
  start / end (the sampler's own markers, so keys play the range at once); a blue press switches blue / green to the
  loop points (shown in grey, in blue / green while edited), white zooms (Shift: move the selection),
  red sets the volume of the whole sample (−60 to +24 dB, applied on close; louder clips peaks above full scale), Shift + red scrolls (with transient snap
  on: sets the detection sensitivity, shown as `tr 1`…`tr 7`), red press snaps to zero crossings / transients /
  off. T1 trim (Shift: DC offset), T2 zero (Shift: fade mode: in / out / both, linear / power / exp, length on blue),
  T3 normalize, T4 reverse; Shift + left undoes a trim. Lift / scissors / drop copy, cut and paste the selection
  (paste also onto the tape or another sampler slot). Shift shows the alternate key labels. Closing saves

- **drum sample editor**: on the drum page hold **drum** and press **scissors**: the same editor for the pad played
  last (exact to the sample; pressing a key selects and shows its pad). T1 `fit` trims the pad's silence, Shift + T3
  `auto` cuts the kit into pads (first 24 hits, or 1–24 equal slices; preview, blue sets the sensitivity (`hits 1`…`hits 7`) or the number of slices (equal),
  Shift + left undoes).
  Cut zeroes, drop overwrites (up to the next pad). A red line shows the play position (also in the synth editor). Tapping **synth** or
  **drum** alone closes the editor and goes to that mode (synth: its T1 page)

- **perc** (by Serhii Tonkoshkuryk): a PO-32 / Microtonic style drum synth, in two plugins. **percsyn** is a synth
  engine (one sound across the keyboard, 10 built-in sounds and 16 places for PO-32 transfers recorded into the
  slot's sample). **perc** is a drum type: a kit of 24 sounds, one per key; the pages edit the sound itself (T1 tone, T2
  noise, T4 mix; Shift + turn the second layer), Shift + blue browses presets and transferred sounds; hold a key and
  press Lift to copy its sound, hold another and press Drop to paste it (also between kits). Patch model
  after libpo32 (MIT, Eric Lewis). How the sounds, the kit and a PO-32 transfer work: [perc](#perc-the-po-32-drum-kit)

- **sampler+** (`samplerplus` plugin, by pcppcp): a synth type next to the stock sampler (Shift + T1, `sampler+`),
  the stock sampler's sound and presets plus loop crossfade, ping-pong, loop in release, pitch envelope, drive,
  random start, velocity → start, reverse, tempo sync (the region or loop lasts 1/4 … 8 bars, repitched) and a
  sample browser (T1 white press, the sampler presets). T2 is an envelope page as on drum+: attack / decay /
  sustain / release with curve and hold, filter (type, cutoff, resonance, envelope and velocity amount). Shift + T2
  is the play mode page: blue play mode, green portamento, Shift + white / red cutoff / resonance (press: envelope /
  velocity → cutoff). The region
  is still edited in the sample editor (synth + scissors). Without the plugin a sampler+ sound plays as the stock
  sampler and keeps its settings

- **factory drum kits without silent tails**: the 14 kits take 1.43 MB less flash; every hit sounds the same. The
  patcher trims your own firmware's kits (no TE audio in the patch data); after op1-sdk's drumtrim (MIT)

## perc: the PO-32 drum kit

perc is the sound engine of the Teenage Engineering PO-32 tonic (Microtonic) on the OP-1, by Serhii Tonkoshkuryk
(tonkoshkurik); the patch model, parameter maps and the transfer reader follow libpo32 (MIT, Eric Lewis). It is two
plugin files: **perc**, a drum type (in drum mode press Shift + T1 and pick PERC, next to DRUM, DBOX and DRUM+), and
**percsyn**, a synth engine with one sound across the keyboard.

### The sound

Every sound is one PO-32 patch of 21 values: an oscillator (sine, triangle or sawtooth; pitch, attack, decay) with a
pitch bend (decay, sine or noise modulation; rate and amount), a noise generator (low-pass, band-pass or high-pass
filter with frequency and resonance, and an envelope that is exponential, linear or modulated, with attack and
decay), the mix between oscillator and noise, distortion, one EQ band, the level, and three velocity amounts
(oscillator, noise and bend). A sound has two sides, **a** and **b**; the morph (T4, Shift) moves between them.
The sounds are synthesised, not played from a sample.

### The kit

A perc kit has 24 sounds, one per key. A new kit starts as 24 library presets (kick, snare, hats, toms, cymbals,
bells, shakers, percussion). The pages edit the sound itself: **T1** tone, **T2** noise, **T4** mix (T3 is the stock
FX page). Turn a knob to change a value, Shift + turn for the second layer, press an encoder to change a mode (wave,
modulation mode, filter type, envelope shape). On the Shift layer of T1, blue is **sound**: it browses the library
presets and the sounds of a transfer. Shift + blue press brings the key's own preset back (factory), Shift + red
press undoes the last place, factory or browse, and again steps forward.
Hold a key and press **Lift** to copy its sound, hold another key and press **Drop** to paste it there, also into
another perc kit (one undo); without a key held, Lift and Drop are the stock ones.

A kit is saved as a normal drum patch with an extra `op1r` entry, so it shows in the OP-1's preset browser and saves
like any kit. Its sample is not played: it only holds a transfer recording.

### PO-32 transfers

A PO-32 transfer is sound. Microtonic and the PO-32 exchange patches as an audio signal: the sounds are encoded in
small packets with a CRC behind a preamble and sent as a phase-shift-keyed tone, which can be played, recorded or
saved like any audio. The "PO-32 Data" files that sound designers share are that signal. One packet is one side of
one sound (the instrument, left for side a and right for side b, and the 21 values), so a whole Microtonic kit is 16
instruments with both sides.

perc reads it like this:

1. **Record the transfer into the kit's sample.** Record it from the OP-1's input on a perc slot, or load the audio
   file as the sample with the sample browser. A drum kit's sample holds 12 s, enough for a whole kit; a synth slot's
   holds 6 s (the preamble and about 13 patch packets).
2. **perc decodes it in the background.** The page shows `reading..` while it works. Only the sounds are used: the
   pattern, state and knob packets of a transfer are read for the framing and then skipped.
3. **The new sounds are offered.** The page says `4 NEW > F#2-A2`: the new sounds are previewed on the keys from
   the selected one forward, so you can play them. Turn blue to choose the key they start on, press blue to **place**
   them, press red to **skip**. A place is one undo.
4. **The kit remembers the recording.** Loading the kit again does not offer the same sounds again. A placed sound is
   edited like any other.

In **percsyn** the decoded sounds become the po-32 types of the synth, in Shift + blue after the 10 built-in sounds.

| perc drum | |
|---|---|
| ![perc T1](images/perc_drum_t1.png) **T1 tone**: the oscillator and its bend (a kick) | ![perc T2](images/perc_drum_t2.png) **T2 noise**: filter and noise envelope (a snare) |
| ![perc T4](images/perc_drum_t4.png) **T4 mix**: mix, drive, EQ and EQ gain (Shift: morph between side a and b, level) | ![perc Shift T1](images/perc_drum_t1_shift.png) **Shift + T1**: sound browser, velocity, bend velocity and bend rate |
| ![perc transfer](images/perc_drum_transfer.png) **a transfer waiting**: 4 new sounds from F#2; blue turn the key, blue press place, red press skip | ![perc placed](images/perc_drum_placed.png) **placed**: the first of them, on F#2 (text in the OP-1 font on the device) |

---

Something wrong or missing? [Open an issue](https://github.com/pcppcp/op1r/issues).
