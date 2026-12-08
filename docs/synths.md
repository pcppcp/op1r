# Synth engines

[op1r manual](index.md) · [Install and update](install.md) · [Synth engines](synths.md) · [Effects](effects.md) · [LFOs](lfos.md) · [Sequencers](sequencers.md) · [Drums and samplers](drums.md) · [Tape](tape.md) · [Mixer and audio](mixer.md) · [MIDI and sync](midi.md) · [Keyboard, clock pages and tools](system.md) · [Plugin files](plugins.md) · [Screens](screens.md)

Engines that come with op1r, as plugin files (install / remove them one by one: [Plugin files](plugins.md)). Pick one like a stock engine: synth, **Shift + T1**.

- custom synth engines with their own screens: **supersaw** (chainsaw), **fmbell** (bell), **granular**; they follow note velocity
  - **granular** plays the slot's sample: press **input** on a granular slot for "keyboard to sample" and record
    straight into it (the slot stays granular); **white press** = sample browser (the sampler presets, as on
    sampler+; the slot stays granular); **red press** = page 2, sample gain (0–4×); values shown in ms / s / ×

- animated **lab screen for the stock iter synth**: gauges follow the knobs; bubbles, flame, falling dashes, voice
  dots and a note display react to the knobs and to what you play (graphic: `iter-lab.svg` from
  [op1repacker](https://github.com/op1hacks/op1repacker), MIT License, © 2016 op1hacks)

- more synth engines: **mixtur** (subharmonic organ after Oskar Sala's Mixtur-Trautonium), **arc** (Duddell's
  singing arc); more FX: **palme** (Ondes Martenot Palme / Métallique diffuseur), **in a room** (Alvin Lucier's
  *I am sitting in a room* as a looping FX), **steve** (Steve Reich's phase process: capture a loop, 2–4 copies drift
  apart as in *It's Gonna Rain* / *Come Out* or move one unit at a time and lock as in *Piano Phase*; one rabbit per
  copy on the screen; stereo on the master, A left, B right)

- from **hundekraft 3.2.3**: the **moai**, **reactor** and **bloodmoon** (by Nola Drift) synth plugins and the
  **rackverb** FX

- **aether**: a tilt theremin. The key sets the note; tilting the OP-1 forward / back bends the pitch, raising the
  right side fades the volume out, shaking adds vibrato (the angle at the key press is "home"). Blue pitch range,
  green timbre, white vibrato, red volume tilt; presses: dead zone, tilt for the full range, vibrato rate. Its
  screen (graphics by DAN76/Rackes) is a satellite dish that turns with the tilt (dials and sliders show the knobs and page-2 values)

- **brassophone** (synth plugin, by nvmsocool): brass from a phase-warped sine whose timbre and pitch follow the
  envelope, with vibrato that fades in on held notes; a Dr. Seuss-style horn screen whose parts move with the knobs

- **reedie** (synth plugin, by nvmsocool): a physical-model reed (a nonlinear reed driving a two-tap bore) that goes
  from clarinet to oboe to pipes that were never built; knobs: air, chatter, lip pressure, bore

- **windwood** (synth plugin, by nvmsocool): a physical-model clarinet (reed, air flow and bore simulated sample by
  sample, fitted to recordings of a real clarinet), playable over the whole keyboard without a register break

- **vapora** (synth plugin, by AiAAAA): six-voice PADsynth pads, two detuned playback heads per voice. Blue morph
  (press: 14 characters), green thickness (press: interval of the second head), white brightness, red motion (press:
  speed). Its screen is an ocean under a sky with seven suns; notes ripple the water, Shift shows the values. 15
  factory presets in [op1r-src](https://github.com/pcppcp/op1r-src) (`synth_sdk/plugins/vapora/presets`)

- **blot** (synth plugin): TB-303 style acid bass: saw to square into the TB-303 ladder of Open303 (by Serhii
  Tonkoshkuryk) with a decaying filter envelope and accent (velocity 100 and up: further, faster, louder; with the keys at full velocity, set a lower
  keyboard velocity to choose). Blue cutoff, green resonance, white envelope mod, red decay; **Shift + turn**: blue
  waveform, green accent amount, white drive. Slide: mono / legato play mode with portamento. Its screen is an acid
  house smiley: blue eyes open with the cutoff, the green smile grins with the resonance, notes open the mouth, red
  drips grow with the decay, an accent winks, drive makes the face wiggly; the values below (Shift: the second ones)

- **dddd** (synth plugin): harsh noise. Paraphonic: the first key sets the pitch, further keys add to it. Blue
  source, green feedback, white destroy, red hands; a limiter keeps it from clipping. Wasp screen

- **cross** (synth plugin, by Bomb-X): a monophonic bass voice in the spirit of a three-oscillator ladder synth:
  two oscillators and a sub into a four-pole ladder filter with its own envelope, then a level-compensated drive.
  Last-note priority; letting go hands the voice back to the newest held key, legato. Blue cutoff, green resonance,
  white filter envelope amount, red drive; **Shift + turn**: blue wave (saw, saw + sub, square + sub, narrow pulse),
  green detune (0–25 cents, a fifth, an octave), white filter decay (5 ms – 2 s). From
  [Bombix34/CROSS](https://github.com/Bombix34/CROSS) (GPL-3.0)

- **engine+**: hold Shift on the page of fm, digital, string, cluster, phase, dna, voltage or pulse and turn the four
  knobs: drive (blue), a 4-pole low-pass (green), its resonance (white) and bit-crush (red), per sound, saved with it.
  The labels show while Shift is held (beside the graphics on fm and digital, over the dimmed page elsewhere); sounds
  that never used it play as before. About 1.5 % CPU per playing voice with all four on. Stages after
  [op1-sdk](https://github.com/BertBrandstifter/op1-sdk)'s engine_plus (MIT)

---

Something wrong or missing? [Open an issue](https://github.com/pcppcp/op1r/issues).
