# Plugin files

[op1r manual](index.md) · [Install and update](install.md) · [Synth engines](synths.md) · [Effects](effects.md) · [LFOs](lfos.md) · [Sequencers](sequencers.md) · [Drums and samplers](drums.md) · [Tape](tape.md) · [Mixer and audio](mixer.md) · [MIDI and sync](midi.md) · [Keyboard, clock pages and tools](system.md) · [Plugin files](plugins.md) · [Screens](screens.md)

Synths, effects, sequencers, drum / sampler types and tools are plugin files on the OP-1 (`plugins/`).

- **synths, effects, sequencers, drum+, sampler+ and tools as plugin files**: loaded at boot from `plugins/`, installed / removed one
  by one (web patcher or `op1push.py`) without a firmware update; a plugin that locks the OP-1 at boot is skipped on
  the next boot. Euclid, dots, oracle and peal are sequencer plugins: without the file a sound that uses one loads with
  the pattern sequencer. drum+ (`drumplus`) is a drum plugin: without it drum+ kits play as normal kits. In both cases
  the saved data comes back when the plugin is installed again

- **firmware update over USB MIDI SysEx**: `tools/op1push.py` (op1r-src) or the web patcher stage changed files
  while the OP-1 runs; the OP-1 then asks (T1 restart and apply, T2 cancel). te-boot is never written

- **tool plugins** can take keys, encoder turns, run an audio block and draw over the tape screen (op1r 82); a tool
  too big for the main memory heap is loaded into the second one. Chop And Punch and randomiser are tool plugins

**Choosing synths and FX:** the custom synth engines and effects are plugin files (`plugins/<name>.op1p` on the
OP-1), loaded by the firmware at boot. `--plugins` (or the ticks in the web patcher) picks which ones are installed;
`--info` lists the names. Sounds that use a missing one play the stock iter / filter until it is back, then they find
it again by name. With a selection the checksum differs from the one below: the firmware is still verified against
the reference build, each plugin file against its own checksum.


**Managing them later:** an OP-1 that runs op1r 34 or newer needs no firmware file for this. The web patcher
(**Connect OP-1**, section 3) shows the installed synths / effects, installs ticked ones and removes unticked ones over
USB MIDI; the OP-1 asks before anything changes (T1 restart and apply, T2 cancel). From the command line:
`op1push.py --port … --list` / `--delete plugins/<name>.op1p` / `--files plugins/<name>.op1p` (op1r-src).
Only install plugin files from people you trust: a plugin is program code with full access to the OP-1.

Writing your own: [PLUGINS.md](https://github.com/pcppcp/op1r-src/blob/main/synth_sdk/PLUGINS.md) (op1r-src).

---

Something wrong or missing? [Open an issue](https://github.com/pcppcp/op1r/issues).
