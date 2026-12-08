# LFOs

[op1r manual](index.md) · [Install and update](install.md) · [Synth engines](synths.md) · [Effects](effects.md) · [LFOs](lfos.md) · [Sequencers](sequencers.md) · [Drums and samplers](drums.md) · [Tape](tape.md) · [Mixer and audio](mixer.md) · [MIDI and sync](midi.md) · [Keyboard, clock pages and tools](system.md) · [Plugin files](plugins.md) · [Screens](screens.md)

Choose an LFO type with **Shift + T4**.

- **quad** LFO: four LFOs in one slot, one row each: live output, frequency, amount, target and type
  - blue frequency (0.05–20 Hz) or tempo division, green amount (±100 %), white target (synth / drum engine knob,
    envelope A D S R, FX knob, or another LFO's frequency / amount / phase offset (F / A / O), shown as a
    symbol plus a dot in the knob / LFO colour; an LFO can't target itself; with a plugin engine / FX also their page 2
    knobs blue / green / white, shown with two dots `:`, right after the page-1 knobs), red type
  - types: **VOIC** (per voice), **FREE** (free-running), **GATE** (restarts at note-on), **MONO** (restarts at every
    note-on, shared), **SHOT** (one cycle after note-on, then holds), **RAND** (new random value per note)
  - press an encoder to select LFO 1–4; **Shift + press** mutes / unmutes that LFO (a short fade, it keeps running;
    saved with the sound, needs op1r 64 or later)
  - hold **Shift** for a table of all four LFOs: blue phase offset, green smoothing, white waveform (sine, triangle,
    ramp up/down, square, sample & hold, **lorenz x / z**: the Lorenz attractor, smooth and never repeating; blue
    then sets its chaos R28 … R14), red sync to the OP-1 tempo (4/1 … 1/32, triplets)

- **quad LFO, Shift page 2** (op1r 82): hold **Shift** on the quad LFO page, then **<** or **>** switches what Shift
  shows between the table above (page 1) and page 2; two dots above T4 show which. Page 2, one row per LFO (press an
  encoder to select it): **blue** rate multiplier **/256 … x4** in powers of two, for free and synced LFOs alike (the
  middle column shows the resulting cycle: a period such as `4m29`, or a division such as `1024/1`), **red** polarity
  **-** / **+-** / **+** (synth and drum LFOs; the master LFO keeps its polarity on page 1). Saved with the sound; sounds
  without it play x1, +-. Example: a free LFO at 0.95 Hz / 256 takes about 4.5 minutes per cycle

- **pond** LFO: four species competing for one pond (a chaotic Lotka–Volterra system): four outputs, each with its
  own amount and target (press an encoder to select species 1–4); blue speed, green chaos (a gentle regular swing at
  0 %, irregular booms at 100 %), white amount, red target; Shift: blue free / sync, green retrigger at note-on. The
  screen draws the system's trail, each dot in the colour of the species that led then, and four population bars

- **hvnsg8s** LFO (Heaven's Gates, by lessavyfav): a patterned trance gate with editable steps; choose it with Shift + T4

---

Something wrong or missing? [Open an issue](https://github.com/pcppcp/op1r/issues).
