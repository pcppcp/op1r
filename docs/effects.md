# Effects

[op1r manual](index.md) · [Install and update](install.md) · [Synth engines](synths.md) · [Effects](effects.md) · [LFOs](lfos.md) · [Sequencers](sequencers.md) · [Drums and samplers](drums.md) · [Tape](tape.md) · [Mixer and audio](mixer.md) · [MIDI and sync](midi.md) · [Keyboard, clock pages and tools](system.md) · [Plugin files](plugins.md) · [Screens](screens.md)

Custom effects work on the synth and drum FX slots and as master FX (mixer).

- custom FX with their own screens, usable on instruments **and as master FX** (mixer):
  - **tape**: vintage tape echo (time with tape-speed pitch bends, feedback up to self-oscillation, wow &
    flutter, age); press blue for **heads** (1, 2, 3 play heads, dotted, swing), press green for **mix** (dry / wet);
    turn white past the longest time to **sync** the echo to the tempo (1/16 … 1/2, dotted, triplets: the white dial
    becomes a window with the division), turn back down for free time
  - **clouds**: granular texture FX, a port of Mutable Instruments Clouds (position, size, pitch, density;
    encoder presses switch to a second page, red press freezes)
  - **reverb**: lush plate/hall reverb, a port of the Mutable Instruments Elements reverb (time, tone, diffusion,
    mix); its own screen (Kali: graphics by DAN76): blue shows 1–6 arms, green fades in the fire (tone), white brightens the skulls,
    red lights the mix scale
  - **nostromo**: Dattorro plate reverb as room / plate / hall with the Chase Bliss CXM 1978's controls (mid decay,
    bass, treble, pre-delay, mix; HIFI / STD / LOFI clock with Lexicon 224-style 12-bit converters; 27 programs of
    type × diffusion × tank mod); its screen draws the impulse response with the Nostromo from Alien riding the tail

- **ESC_CODE's Delay Trio** (FX plugins, after Tom Erbe / SoundHack's +delay, +pitchdelay and +bubbler):
  - **delayed**: delay up to 1 s, feedback to 200 % through a resonant filter. Press white: reso, press red: freeze.
    Shift + turn: LFO rate, depth, shape (sine, tri, square, up, down, rand), phase; Shift + press: second layer
    (smooth LFO)
  - **pitch delay**: repeats pitch-shifted by 0 .. +12 semitones or just intervals; press white: octave -3 .. +3,
    Shift + red: loop depth
  - **bubbler**: granular delay, up to 8 grains. Press blue: size, green: pitch (-12 .. +12 or **key**: the last
    played note), white: filter. Shift + turn: spread, jitter, size variation, reverse chance; Shift + press: second
    layer (pitch variation, resonance)

- **ENTE** (FX plugin): sidechain compressor. Blue thresh, green ratio (up to inf = ducking), white release, red
  **source** (one entry per click, wraps): self (a plain compressor), t1–t4 (a tape track, before the fader: a muted
  "ghost kick" track still triggers), tape (all tracks), in (mic / line input), inst (master only: the live
  instrument), beat 1/1 … 1/16t (pumps on the tempo, no audio needed). Press blue / green / white: attack, makeup
  (0 … +24 dB), hipass (sidechain high-pass). Stereo on the master with one linked gain; with the master FX source (Shift + mixer
  T2) on instrument, a kick on t1 ducks only your live playing. Its screen is a rubber duck squeezed flat by the gain
  reduction

- **bitsy** FX (by lessavyfav): a lo-fi delay whose read head runs through AND / OR / XOR / MSK logic gates

- **woof** FX (by lessavyfav): overdrive, distortion and fuzz in seven models, stereo on the master

- **palme** (Ondes Martenot Palme / Métallique diffuseur), **in a room** (Alvin Lucier's *I am sitting in a room* as a
  looping FX) and **steve** (Steve Reich's phase process): see *more synth engines* on [Synth engines](synths.md)

---

Something wrong or missing? [Open an issue](https://github.com/pcppcp/op1r/issues).
