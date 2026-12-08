# MIDI and sync

[op1r manual](index.md) · [Install and update](install.md) · [Synth engines](synths.md) · [Effects](effects.md) · [LFOs](lfos.md) · [Sequencers](sequencers.md) · [Drums and samplers](drums.md) · [Tape](tape.md) · [Mixer and audio](mixer.md) · [MIDI and sync](midi.md) · [Keyboard, clock pages and tools](system.md) · [Plugin files](plugins.md) · [Screens](screens.md)

USB MIDI control, sequencing and clock.

- **MIDI CC control** (USB MIDI), two groups, each on its own channel: COM → OP-1 page, hold **Shift**: **green** KEYS
  CH (default: the OP-1's channel), **white** PARAM CH (default off), **red** FEEDBACK on / off (the OP-1 sends the
  same CCs when you press keys / turn knobs, so a controller or DAW follows)
  - keys: CC = key code + 5 as in the OP-1's own CTRL mode, value ≥ 64 press / < 64 release: 5 help, 6 metronome,
    7–10 synth/drum/tape/mixer, 11–14 T1–T4, 15–17 lift/drop/scissors, 21–25 and 50–52 the keys 1–8,
    26 sequencer, 38/39/40 REC/PLAY/STOP, 41/42 left/right, 43 Shift, 48 mic/input, 49 COM; encoders CC 102–105 =
    blue/green/white/red, relative (1–63 up, 65–127 down), on every screen
  - params (absolute 0–127 over the knob's range, changes the sound like turning the knob; page 2 = plugin engine /
    FX page 2 blue / green / white, LFO Shift knobs): 12–15 / 16–18 synth engine / page 2, 20–23 synth envelope
    A D S R, 24–27 / 28–31 synth LFO / page 2, 33–36 drum engine of the target pad, 37 drum target pad (default the
    last played), 40–43 / 44–46 synth FX / page 2, 48–51 / 52–54 drum FX / page 2, 56–59 / 60–63 drum LFO / page 2,
    70–73 / 74–76 master FX / page 2, 78–81 drum envelope, 102–105 track 1–4 volume, 106–109 pan (64 = centre),
    110–113 mute (≥ 64 muted), 114–117 aux FX send, 118 tape input level. FX / LFO switched off: ignored

- **MIDI sequencer** (opt-in: clock screen + **T2**, green knob **MIDI SEQ ON**): **SEQ + TAPE** opens a 4-track MIDI
  recorder that runs with the tape (same position, play / stop, loop, markers). **T1–T4** select the track
  (Shift: mute), hold **REC** to record the selected track (Shift + REC latched); from stop, REC held or Shift + REC
  waits for the first note, which starts the tape (recording then stays on until STOP), and **REC held + metronome**
  counts in (4 / 8 / 16 beats, settings page) before it starts. **Shift + blue** turn sets the quantize grid (off,
  1/4 … 1/32, 1/8T, 1/16T): a take's notes snap when it ends; **Shift + blue press** quantizes the selection. **White press** switches between
  the track's input and output, **white turn** chooses I (keyboard), S (stock sequencers / arpeggio), M1–M16 (USB
  MIDI channel) as input and I (instrument), S (stock sequencer), M1–M16 (USB MIDI out) as output. **Scissors** sets
  the selection start / end, **lift** cuts it from the track (Shift + lift: all tracks) and moves the playhead to the
  first note, **drop** pastes at the playhead. Notes and CCs, saved in one song file; TAPE leaves the view

- **MIDI sync** (tempo sync = MIDI in): on MIDI START the stock pattern sequencer, dots and euclid restart so their
  first step falls on the master's downbeat, also right after a pause; notes then follow the external clock within
  about 1 ms

- **pulse clock in**: follow an analog / modular clock on the input jack. Tempo page: green on a follow mode (SYNC, or
  PO SYNC with the link), **Shift + white** = PPQ 1 / 2 / 4 / 24 / 48 (one step from MIDI goes to 4; MIDI = stock).
  `PPQ 4` above the sync box and a dot per detected pulse; the first pulse starts the OP-1 like MIDI start, 2 beats
  without pulses stop it; MIDI clock is ignored meanwhile. Use an attenuator for 5–10 V modular clocks.
  Tempo page **T2**: the pulse sync page (tempo from the pulses, pulse level against the trigger; blue rate, green
  start auto / manual, white edge rise / fall, red level auto / 1–6; **Shift + red** channel both / left / right:
  with one channel the other stays the input's audio). The input is muted while following on both channels.
  `tools/pulse_clock.py` (op1r-src) sends test pulses from a computer's headphone output (`--tone` adds audio on the
  other channel)

- hidden **OP-Z controller mode** in COM → CTRL, switched on by the SysEx `F0 00 20 76 00 01 03 F7`
  from the host (any MIDI tool that can send SysEx; `F0 00 20 76 00 01 00 F7` switches it off)

---

Something wrong or missing? [Open an issue](https://github.com/pcppcp/op1r/issues).
