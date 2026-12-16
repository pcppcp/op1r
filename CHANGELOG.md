# Changelog

Newest first. Each entry lists the changes since the previous push and the output checksum of
`patch_op1.py` for that version. The input is always the original R246 image.

## 2026-12-16 11:12 — op1r 84

Output `f187f56071b787879814756ebfa79eccc46599e68103d651bce46df6729f42cf` (all plugins)

### New
- **Scenes for the sound:** scenes now also hold synth values (engine incl. page 2 of plugin engines, envelope, FX
  incl. page 2, LFO) and drum values (envelope, FX, LFO). They apply to whatever sound / kit is active; the popup's
  second page (blue push) shows the instrument you used last.
- **Scene assignment with COM + M1 / M2:** hold COM and tap M1 (scene A) or M2 (scene B); a box in the middle shows
  the scene ("A 03"). Turning knobs changes only the scene, the pages show its values, the keyboard picks the scene
  (white keys 1 – 14, the last two black keys 15 / 16), lift / drop / scissors copy / paste / cut it. Shift and the
  encoder presses keep it on; any other key only ends it. M1 / M2 alone are stock again in the mixer, synth and drum.
- MIDI CC 85 / 86 (params channel) pick scene A / B.
- **Tape backup:** in disk mode the drive has the tape's clip list as `tape.db`; `tools/op1tape.py backup DRIVE OUT`
  (op1r-src) copies only the recorded clips and can render the four tracks as WAVs.
- **Delayed / Pitch Delay** (ESC Delay Trio 1.1.0): turn TIME past 1 s for tempo sync (1/32 … 2/1).

### Improved
- **ELSE-MARIE:** slots load their audio further ahead (two chunks instead of one), the most urgent first, from a
  larger cache; the slot page draws about 4x faster (CPU with 12 slots playing ~80 % -> ~40 %).
- ESC Delay Trio DSP updates (Bubbler's faster grains, Delayed's freeze, Pitch Delay's lighter steady state).
- **Chop And Punch 0.28** (by lessavyfav): Order and 2x keys, chops from the tape's bar line, loop length with push +
  turn of orange, saved orange settings, timing fixes.

### Fixed
- **Disk mode on Linux:** the drive no longer hangs when Linux probes it (SMART / cache commands R246 does not know);
  it mounts like on macOS.

## 2026-12-09 23:06 — op1r 83

Output `7450e06366a995342ccdbbb61ea0e0bab08b8a1c37f4641282cb436d3dcae006` (all plugins)

### New
- **Scenes** (Octatrack style): 16 global scenes of mixer and master values, two at a time (A, B) with a crossfader.
  In the mixer hold M1 (A) or M2 (B) and turn: track volume, Shift + turn pan (or aux send), EQ low / mid / high
  on T2, the master FX knobs on T3; only the scene changes, the page shows its values while held. On the tape screen
  hold M1 / M2 to jump to a scene; Shift + M1 opens the scene popup: blue = the crossfader (Shift: fine steps),
  green / white pick scene A / B, Shift + green / white press clears it. M1 / M2 held + lift / drop / scissors copy,
  paste and cut a scene (also on STEFAN and ELSE-MARIE). MIDI CC 119 on the params channel moves the crossfader, with or without the popup.
  M1 / M2 do this instead of the stock mixer tricks.

### Fixed
- Short notes over the tape screen (e.g. Chop And Punch) showed the previous text when two came one after another.

## 2026-12-08 09:38 — op1r 82

Output `00a7f245e94ade69627b91b6885519e54d25325a1f5c9f35e01775af4f1405be` (all plugins)

### New
- **Chop And Punch** (by lessavyfav, 0.25): tap key 6 on the tape screen or the mixer with the tape playing and the
  keyboard plays the tape: 16 chops of the bar under the head taking turns on the grid, lengths, Back, Up / Down and
  Latch; Shift for 19 punch-in effects on the whole mix or single tracks, and a loop that records them. Let go and
  the tape lands where it would have been. Off while STEFAN is on.
- **CROSS** synth (by Bomb-X): its second targets are on Shift + turn.
- **Quad LFO Shift page 2**: hold Shift, then < / > switch between the Shift table and a page with a rate
  multiplier (/256 .. x4, free and synced: cycles up to minutes or 1024 bars) and a polarity (- / +- / +) per LFO
  (synth and drum; the master keeps its own). Two dots above T4 show the page. Saved with the sound.

### Improved
- Quad LFO: values in the stock font; on the Lorenz waveforms turning blue right raises R.
- Mixer aux sends: the knobs are drawn like the pan knobs, in the same colours.
- STEFAN: the lanes move smoothly while the heads move.
- Bitsy 0.8, Woof 0.16, Heaven's Gates 0.44, Sketch+ 0.41: dim text easier to read.
- Plugins: tool plugins can take encoder turns, run an audio block and draw on the tape screen; a tool too big for
  the main heap is loaded into the second one.

### Fixed
- Scale mode: a key could stop releasing its note (e.g. F after an octave change or a synth / drum switch while
  held); it now recovers as soon as no synth note is held.

## 2026-12-07 08:37 — op1r 81

Output `f3b71dbbfaf165705184dd7967803f43d50d99d45a87e76065437f87fe5d016d` (all plugins)

### New
- **Tape clip editor** (TAPE + scissors on the tape screen): edit the clip under the playhead without loading it whole:
  select, zoom, scrub, play, jump between peaks; trim, cut (silence), normalize, fade in / out / both (linear,
  power, log; heard while setting it), zero, reverse, gain, DC, one undo; lift / drop; save the selection as a
  sampler preset (REC, up to 6 s, with a name).
- **Clip library**: TAPE + s2 saves the clip under the playhead (up to 90 s) with a name, TAPE + s3 lists them
  (preview, load into the clipboard, rename, delete), TAPE + s1 reloads the last one; drop places it on the tape.
- **STEFAN**: Shift + scissors joins two touching clips (green while Shift is held); Shift + s1 / s2 jump to the
  start / end of the clip under the playhead.

### Improved
- The tape stops when a USB MIDI update starts arriving.

## 2026-12-03 17:02 — op1r 80

Output `f9544025cbccda2d0000b9646f38790f4c3c36fb4b2ce79127b63b7a33f60888` (all plugins)

### New
- **BITSY** FX (by lessavyfav): a lo-fi delay that plays your sound back out of order, its read position wired
  through AND, OR, XOR and MSK gates.
- **WOOF** FX (by lessavyfav): overdrive, distortion and fuzz, seven models from tape grit to a choking feedback loop,
  with Pippi the dog barking the wave. Stereo on the master.

### Improved
- **Type lists** (instruments, FX, LFOs, drums): blue moves one entry per click; pushing blue closes the list and shows
  the chosen synth, FX or LFO.
- **FX screens show LFO modulation** on page 1 too (synth, drum and master FX), e.g. Delay Trio's numbers follow TWIST.
- **Groups:** bitsy in delay, woof in character, bubbler in both delay and granular.
- **Heaven's Gates 0.40**: 100 % depth covers a knob's whole range, and it is lighter on the CPU. **Sketch+ 0.40**:
  lighter on the CPU.

### Fixed
- WOOF's model and BITSY's pattern knobs change one step per click.

## 2026-12-02 13:45 — op1r 79

Output `6eb22f14dd1436180747c5c24c98c9bed0145274c69e447f2068dfc4f4e70813` (all plugins)

### New
- **Heaven's Gates LFO** (`hvnsg8s`, by lessavyfav): a patterned trance gate, 30 patterns plus your own edited steps,
  depth, shape, width, swing and a second destination. Choose it with Shift + T4 (synth or drum).
- **Sketch+ sequencer** (`sketchplus`, by lessavyfav): draw lines with the encoders or by tilting the OP-1, erase,
  quantize TIME and PITCH from 0 to 100 % without losing the drawing, shake to clear. Shift + SEQ, then sketchplus.

### Fixed
- Shift + T1 / T3 / T4 shortly after boot could crash with a misaligned access (the type list's titles were set
  before its page was loaded).

## 2026-11-30 12:45 — op1r 78

Output `9e87f43a40ae7dc92bc322bccfe4f7732c17387f8dc13de030e5f9993f3cc302` (all plugins)

### New
- **TILT LFO** (by ESC_CODE, from his One-To-Many set): five LFOs in one. Speed (ms or tempo sync), TILT spreads their
  rates, ROT their phases, MOD moves both. Each LFO has its own wave, depth, an instrument or envelope knob and an FX
  knob as targets. Shift + turn: the overview and pages A to E. Choose it with Shift + T4 (synth or drum).
- **TWIST LFO** (ESC_CODE, One-To-Many): the same five lanes; RANDOM morphs them from the wave (A) to smooth random (E),
  FOLD folds them.
- **STEFAN**: as on the stock tape, Shift + < / > with a loop set schedules the loop range before / after the current
  one (again: further), shown in grey; it takes over when the loop ends, or at once with PLAY.

### Improved
- **Delayed, Pitch Delay, Bubbler** now show ESC_CODE's original screens (with his permission): the running girl and
  her clock, the two children, the boy with his bubbles, all moving with the knobs.

## 2026-11-26 12:30 — op1r 77

Output `025831b1cbf35b0a7f4a72d3c1b55753f6b3c12ae1fb3a912230291faf5f6c24` (all plugins)

### Improved
- **Faster screens**: text and shapes that don't change between frames are now drawn from a stored copy instead of
  being rasterised again (checked pixel for pixel against the original drawing). Pages with moving parts and pages
  you are turning knobs on use noticeably less CPU, e.g. the synth LFO page about 70 % -> 55 %, effect pages with an
  animated picture up to ~14 % less.
- **Label backdrops** (the dark box behind e.g. "FX OFF" over an animated picture) are drawn as one black box: about
  11 % less CPU on those pages; the edge is crisp instead of slightly soft.
- **Lighter screens**: after a key press or a knob turn a still page keeps the full frame rate for half a second, and
  while a key is held (STEFAN's wind no longer lags).

### Changed
- **STEFAN**: S3 while recording arms the loop; it is set to the recorded clip when the recording stops.

## 2026-11-24 15:30 — op1r 76 (bugfix)

Output `1bfdcca1fcda1d2e32788971a04a4bd6ede6bf5c2787c9f8ece9ba7cb906a3c3` (all plugins)

**Please update from op1r 75.**

### Fixed
- **Disk mode**: op1r 75 could crash the OP-1 when presets or kits copied in disk mode were added to its database (a
  wrongly linked fix for apostrophes in names). Fixed, and the build now refuses a hook that is not in place.
- **STEFAN**: erasing the tape puts all four tracks back to 0:00 with the loop points cleared; the track lines and bar
  ticks stop at 0:00 and 6:00.
- **ELSE-MARIE**: a dropped slot shows its waveform right away, not only once it plays.

### Improved
- **Lighter screens**: a page that isn't changing is drawn every fourth frame until you press a key or turn a knob
  (after Opus 2): the GUI's share of the processor on an idle page drops by about half (synth 18 -> 8 %, drum 12 -> 8 %).

## 2026-11-24 14:00 — op1r 75

Output `ac4f1ba1e4d2dcf7420390f2c3fbbd09d61ba1c49e07f0a22a912c1b428a2287` (all plugins)

### Added
- **engine+**: Shift + turn on the fm, digital, string, cluster, phase, dna, voltage and pulse pages sets drive,
  filter, resonance and bit-crush per sound (after op1-sdk's engine_plus, MIT).
- **Factory drum kits without silent tails**: 1.43 MB less flash, the same sound (after op1-sdk's drumtrim, MIT).

### Fixed
- **STEFAN**: lifting a clip over 90 s no longer crashes the OP-1; it shows the stock "max. lift: 90 secs!" note.
- **ELSE-MARIE**: a slot over 90 s is no longer emptied when lifted; the same note shows.
- **STEFAN**: markers, bar ticks and clips keep their spacing while the tape moves.
- **Metronome**: its level no longer drops to 0 after a count-in (found by hundekraft 3.3.2).
- **Disk mode**: a kit or preset with an apostrophe in its name or folder no longer crashes the OP-1 when copied in
  (found by hundekraft 3.3.2).

## 2026-11-24 09:40 — op1r 74

Output `f62c28d8e729cd6c98c0f7c9e40b98da21ec2a219ad66796d70e074159d8bc8c` (all plugins)

### Changed
- **tape FX**: feedback now means what the knob says, also with age turned up (age used to multiply it up to 3x,
  so echoes at 33 % never died out). Sounds saved with age above 0 have shorter echoes. No more DC offset after long
  feedback runs (PR #85 by tencur).

### Fixed
- **brassophone**: no more full-scale clicks on low notes (PR #84 by tencur).

### Docs
- README: a perc section on the PO-32 drum kit, transfers and its screens (PR #14 by tonkoshkurik).

## 2026-11-20 21:10 — op1r 73

Output `7f06d37be377e8a9c399dcec4d27e275c90fd479006e09f35f9a14ae62d86868` (all plugins)

### Added
- **perc drum**: hold a key and press Lift to copy its sound, hold another and press Drop to paste it, also between
  kits (PR #81 by tonkoshkurik).

### Improved
- **Sharper screens**: text and straight lines of op1r's screens land on whole pixels of the OP-1's panel, whichever
  panel it has (after hundekraft 3.3.1; the idea u/Infamous_Call_6492's).
- **reedie** and **windwood** run at the OP-1's voice rate: starts, releases and filters as their authors designed
  them, in tune at low notes, and half the CPU per voice (PR #83 by Hundekraft; windwood from hundekraft 3.3.1).

### Fixed
- **granular**: clock sync stays on after a restart or a preset reload (PR #80 by tencur).
- **Development updates**: a nearly full flash or a firmware that can't be loaded no longer leaves a truncated
  database or a boot loop; a failing update is given up after two tries (PR #78 by tencur).
- **perc**: a kit loading while another kit is saved can no longer mix their sounds (PR #79 by tencur).
- **Keys**: a key release follows its press, also when the page changed while the key was held (PR #75 by tencur).
- **Tape**: punch-in can no longer start after punch mode was turned off; the saved markers survive a key press during
  their first load; Shift + Drop keeps a four-track lift when the Drop can't happen (PR #76 by tencur).
- **Plugin loader**: no small memory leaks per boot, drum plugins don't rewrite their database row every boot, a
  refused file no longer takes the FX fast memory (PR #77 by tencur).

## 2026-11-17 16:15 — op1r 72

Output `17d63b5bac3519a094f925ea284a6706ed1e424de6572cb3f30d500b89ade32a` (all plugins)

### Added
- **delayed**, **pitch delay**, **bubbler**: ESC_CODE's Delay Trio (after Tom Erbe / SoundHack) as FX plugins, with
  their Shift pages (two Shift layers) and bubbler's key pitch.
- **FX Shift layers** for plugins: Shift + turn edits up to eight more saved values per FX, Shift + press switches
  layers; plugins can also read the last played note (SDK, PLUGINS.md).
- **Type lists**: every plugin now has its group (Shift + T1 / T3, white).

### Improved
- **FX list**: scrolling through effects no longer clicks (a short fade over the switch; from hundekraft 3.3).
- **Lazy screens**: stock screens load in the background only while no key or knob is used (hundekraft 3.3), and
  never wait on their own load (a display freeze of several seconds after boot, PR #74 by tencur).
- **MIDI CCs** on sound parameters keep the delayed save: a DAW sweep writes op1.db once, not per batch (PR #73).
- **Web patcher**: plugin files and the selection are checked against the OP-1's loader limits before anything is
  built or sent; sending synths / FX to an older op1r asks first (PR #13 by tencur).

### Fixed
- **Sound saves**: a patch over ~5000 bytes or with a quote in a name no longer stops the OP-1 (from hundekraft 3.3).
- **drum+**: a hit still sounding after a kit switch keeps its own kit's settings (from hundekraft 3.3).
- **Crashes while editing**: knob edits, the sample editor and MIDI CCs wait for a running background save of the
  same sound; patch loads on two threads no longer mix their LFO checks or drum+ data; stock FX knobs are no longer
  clamped to the filter's ranges (PR #73 by tencur).
- **Power-off**: the hang detector is off from the start of power-off, so a long save no longer resets the OP-1
  instead of switching it off (PR #70 by tencur).
- **Tape page**: FREE, the MIDI sequencer view and the update prompt no longer leave the wrong screen behind
  (PR #71 by tencur).
- **Full flash**: op1r no longer stops at boot when one of its tables can't be created (PR #72 by tencur).

## 2026-11-16 16:15 — op1r 71

Output `720a488697a55c3fc7dbda4a741c9214bf1149f9593c6dccf4986f61bb701e10` (all plugins)

### Added
- **Parameter-lock recording** (PLK) on the euclid, dots, chord and grids pages (**T2**): record knob turns of the
  engine and FX over 1/4–16 bars and play them back in a loop, locked to a sequencer slot (every loop or its start)
  or free; STOP halts and restores, clips are saved. Plugins can declare their recordable knobs (`"plock"`).

### Fixed
- **Tape**: a crash in the tape mix (misaligned access in the audio interrupt) that a different memory layout could
  trigger.
- **Pulse sync**: a sequencer following a pulse clock no longer stops and restarts now and then (PR #68 by tencur).
- **Quad LFO**: holding Shift with pond words on the page no longer reads past a table (garbage glyphs); FX / synth
  type lists no longer show garbled names for a frame when white is turned fast; grids shows notes below c0 as
  `c-1` … `b-1` (PR #69 by tencur).
- **Build**: the build stops if code and memory would run into R246's frame buffer (PR #67 by tencur).

## 2026-11-16 11:37 — op1r 70

Output `7a56dfbc65db39e03fcb1e06b4453626ca66f2e6173ad5e9063ee130a194e649` (all plugins)

### Added
- **reedie** and **windwood**: two physical-model reed synth plugins by nvmsocool (a reed you can push from clarinet
  to oboe and beyond; a clarinet fitted to recordings of a real one).

### Improved
- **Sequencers** (euclid, dots, oracle, peal, grids, chord): a running sequence follows the octave arrows (and a slot
  change), as the stock sequencers do. Patterns recorded at octave 0 sound as before; others play shifted by the
  octave they were recorded at (issue #42 by Hundekraft).
- **moai** updated to op-moai v3.27: the CPU guard in two steps (four-note chords keep all their oscillators), drift
  stays in tune, a retrigger on a sounding voice no longer clicks.
- **stutter** (from hundekraft 3.2.6): a tape start is a beat, without a clock it keeps the clock's tempo, and picking
  it no longer costs two audio blocks.
- **hail**: MIX at 0 is the level of FX off (it was 2.5 dB quieter).

### Fixed
- **Sequencers**: an octave arrow while a sequence plays in POLY could leave a note hanging (issue #42).
- **Tape**: lift, drop and erase right after STOP could miss the end of the recording, and a later save could undo
  them (PR #61 by tencur).
- **STEFAN / ELSE-MARIE**: reloading a chunk could play a short burst of erased audio (PR #62 by tencur); a reversed
  or misaligned slot loop no longer drops a block of silence at its wrap.
- **MIDI sequencer**: a read error at boot no longer erases the song; damaged or leaked slots are freed again (PR #63
  by tencur).
- **sampler+**: ping-pong keeps looping when the loop end is turned below the head, the note starts past the loop
  end, or the loop is very short (PR #64 by tencur).
- **dots**: cutting or pasting a running slot could leave a parameter lock in the knob (PR #66 by tencur).
- **moai**: a read before its cutoff table at very low cutoffs.
- Release builds refuse the test switches (PR #65 by tencur); the patch builder keeps the crash decoder's symbol maps.

## 2026-11-16 09:07 — op1r 69

Output `8241023caaf0e7a36baf5b448623101f72a5bf282575ad5e00e8eccf4910d835` (all plugins)

### Added
- **ELSE-MARIE**, a third tape machine (settings: JESPER/OP1, STEFAN, ELSE-MARIE): 12 slots of up to 2:00 on the
  tape (3 per track), each into one of the 4 mixer channels. Record (REC held + a key or PLAY, free or 1/4 .. 16 bars,
  overdub on a playing slot), play / stop now or on the next bar, all slots with tape + PLAY / STOP. Per slot: level,
  channel, pan, envelope (T2), pitch with tape or stretch mode, reverse, loop / once / ping-pong (T3), four LFOs
  (T4), sync to the metronome tempo (the slot's speed follows it). Waveforms on the slot page, perform mode for
  the keyboard, lift / drop through the stock clipboard. Tape erase also empties the slots.
- **Safe mode**: hold help at power-on to start without plugin files and op1r's own data; help + metronome also
  resets op1r's settings (PR #60 by tencur).
- **USB OUT page**: OP-LAB option (R242's MIDI-only USB layout for OP-lab).
- **Performance page** in the resource monitor: the audio callback's code / data stall cycles.
- Web: crash report decoder page (`web/crash.html`) with a symbol map per release (PR #10 by tencur).

### Improved
- Faster stock DSP (rewritten loops from coop-fw by coldsoldr): DSynth, Phase, Voltage, phone, nitro and the master
  cwo / punch / grid / spring / delay. Device: DSynth 6 voices 53 -> 37 %, with master cwo 71 -> 47 %.
- R246's sine table is read from fast internal memory by the stock code too.
- STEFAN: larger chunk cache (48 chunks).

### Fixed
- The tape machine setting (STEFAN) was applied only after the settings page had been opened once; now at boot.
- drum+ core: a stock voice stays stock after a kit switch (PR #59 by tencur).
- Patcher: each `--plugins` name once, `-o` never the input; web: a failed start is retried (PR #11 by tencur).
- README: flashing back to stock needs the stock sounds; don't downgrade below op1r 54 (PR #58 by tencur).

## 2026-11-12 23:10 — op1r 68

Output `78fc4b14ab9637e8b3a1c9e1feea1210086badec856a08f96a08f6905ba5bf71` (all plugins)

### Added
- **Crash screen**: after a crash the OP-1 now shows a report instead of freezing with a buzz ("Congratulations!
  Report this.", the cause, registers and the call chain). Photograph it for a bug report, then press any key to
  restart (it also restarts by itself after about 35 s).

### Fixed
- **Tape**: a recording could lose its newest audio after a restart when its clip left the cache while being saved
  (PR #53 by tencur).
- **STEFAN**: a recording over 6:00 (or back over 0:00) without an own loop became one clip over the whole track; it
  now ends at the tape end, as the stock tape does. Heads and loops stay inside the tape (PR #55 by tencur).
- **Master LFO**: pond with retrig on only pulled the FX knobs down (PR #57 by tencur).
- Switching from the master FX page back to an instrument's custom FX briefly showed the master FX's page; pressing
  DRUM from the synth page briefly showed the stock drum page instead of drum+ / perc.
- Hang detector: it now hears every audio block, and a broken stack pointer no longer stops its reset; the output
  stage self-test no longer writes 4 bytes past its buffer at boot (PR #54 by tencur).

## 2026-11-12 20:09 — op1r 67

Output `9d246f6928d48faf1c921200edbeaf7973990962da846a84e08e3ccff4000ace` (all plugins)

### Added
- **Updates send changed files of the same size** (update protocol 4): the OP-1 now reports a file's checksum, and
  the web updater and `op1push.py` compare it whenever the size matches. A rebuilt plugin or changed screen is no
  longer skipped, and files that really are unchanged are still not sent. Works from the second update with this
  version (the first one still runs on the old firmware's size check).
- **Plugin kit** (in op1r-src, PR #51 by tencur): `pluginkit.py new <synth|fx|seq|tool> <name>` makes a working
  plugin with a screen and a test, `pluginkit.py check` builds and tests it on the PC with previews.
- **Crash screen decoding** (in op1r-src, PR #52 by tencur): every build writes a symbol map;
  `tools/op1crash.py` turns the addresses on the crash screen into function names.

### Fixed
- **Shared presets** can no longer hang, lock or crash the OP-1 (PR #47 by tencur): sampler+ with a damaged
  `"p"` or a start after the end, granular with size and overlap at -1, drum+ kits with negative pad words. A
  preset made with a plugin you don't have opens as iter / filter instead of playing a different local plugin.
- **MIDI sequencer** (PR #48 by tencur): no more hang at every boot after the OP-1 lost power while saving; LIFT of
  more events than the clipboard holds now does nothing instead of losing the rest; quantize no longer deletes a
  note it can't move.
- **Sequencers** (PR #49 by tencur): notes that never stopped in euclid, dots, peal, oracle and chord; euclid
  flooding notes after about 34 minutes; euclid's note label overwriting memory at very low octaves; grids drum
  notes hanging with the drum octave not 0; output S of the MIDI sequencer leaving a key held after a scale or mode
  change.

## 2026-11-12 19:07 — op1r 66

Output `bbf57b8d87cdb4b93a85105c70329585e13c54c342bedb189ff1946c1ad0f24d` (all plugins)

### Added
- **USB out**: the blue knob on the USB out page steps MASTER → + TRACKS PRE → + TRACKS POST. PRE sends the four
  tape tracks before the mixer, POST after each track's volume, level and mute (mono channels: no pan).
- `tools/usb_vu.py` (in op1r-src): live console meters for the USB audio channels (level, held peak, max, clipping).

### Changed
- **USB track outs** are much cheaper: with them on, op1r now does the tape mix itself (one resampling per track,
  Blackfin kernel) instead of a second pass beside the stock mix. On the device: about +1 % CPU over MASTER only
  (before about +6–8 %). With track outs off, the stock tape mix runs unchanged.

### Fixed
- **STEFAN**: a short silence on all tracks after PLAY ends a recording (and after clip edits while playing).

## 2026-11-12 16:50 — op1r 65

Output `15899b5f37db3edcd9bb57f421ef430f61f99ff29482d44b9bbe3bbf7bb93f28` (all plugins)

### Added
- **STEFAN**: **Shift + STOP** / **Shift + PLAY** stop and start the active track alone (its playhead stands, silent,
  no recording; the other tracks play on). Kept across power cycles.
- **Hang detector**: if the OP-1 freezes completely (audio and screen stopped), it restarts by itself after about
  5 s, and the resource monitor (sysmon pages 11–15) shows where it hung. Costs about 20 cycles per audio block.

### Changed
- **STEFAN**: the time reads m:ss:ms, its digits in fixed places (no more jumping); a muted track's number is grey;
  play icon green, stop icon white, both drawn bolder; the track number sits a little lower.

### Fixed
- A screen opened right after boot could be used before it was fully loaded (lazy screens).
- Resource monitor: a crash in the heap view and an overflow in its bottom line.

## 2026-11-12 14:00 — op1r 64

Output `f0742ebf59c937da493a4199a68d4861461404fc65adf8184fbdad97cafd7627` (all plugins)

### Added
- **perc** (by Serhii Tonkoshkuryk, PR #46): a PO-32 / Microtonic style drum synth. **percsyn** synth engine (10
  built-in sounds, 16 places for PO-32 transfers from the slot's sample) and **perc** drum type (a kit of 24 sounds, one per
  key, pages that edit the sound itself, preset / transfer browser). More than one drum engine plugin can now be
  installed next to drum+.
- **Quad LFO mute** (by Hundekraft, PR #41): Shift + encoder press on the quad LFO page mutes / unmutes that LFO,
  saved with the sound. A sound with a muted LFO needs op1r 64 or later.

### Changed
- **Clouds** (PR #40, by Hundekraft, dry end): MIX fully dry is now the level of FX off (it was 9 dB quieter); fully
  wet is unchanged, the middle of MIX has a bit more dry signal.
- **ENTE** (PR #39, by Hundekraft): a newly picked ENTE starts at threshold 0 dB (no ducking until you turn it down);
  makeup goes up to +24 dB. **Saved sounds with makeup get twice the makeup** (an old +6 dB is now +12 dB): turn it
  down if needed.
- **FILTER** (PR #38, by Hundekraft): a newly picked FILTER starts at LP IV, fully open, drive 60.
- Browser updater (PR #9, by tencur): files that may have changed are sent even at the same size when the OP-1 runs
  another op1r (new box "send every file"); a lost confirmation after T1 is no longer reported as "cancelled";
  development builds always get the firmware.

### Fixed
- **sampler+ crashed on synth keys 5–8** (PR #43, by Hundekraft).
- **Sample editor** (PR #44, by tencur): trim then drop / cut no longer loses the kept audio on closing; undo after
  moving markers is exact; a drum drop stops at the next pad; SEQ, REC and the input key close the editor.
- **Tape saves** (PR #45, by tencur): a clip save that fails (full flash, I/O error) keeps the clip dirty and is tried
  again instead of silently losing the take; failures show on the resource monitor page 4 ("tape fail N").
- Boot screen version: `op1r 64`.

## 2026-11-12 10:40 — op1r 63

Output `7e1a309fc677162e4d6b8795589cb9f476777bb637d60e0f8ad8a88bcc7b6982` (all plugins)

### Added
- **Second tape machine STEFAN** (settings page, white **TAPE**: **JESPER/OP1** = stock, **STEFAN**): four tracks
  with their own playhead, speed (1:4 … 4:1, fine with Shift), direction, loop and mute, its own tape screen
  (active track, time, speed, a detail view around the playhead, all four tracks below, record meter). Records onto
  the active track at its speed and loop; scrubbing, bar and marker jumps (wrapping), lift / drop / scissors on the
  active track; loop crossfade at hard seams, click-free start / stop. Feeds the mixer (levels, pan, meters), FX2
  aux and the USB track outputs; runs past the 6-minute tape end; positions, loops, speeds and mutes survive a
  power cycle. Uses the same tape data as the stock machine.
- Hundekraft 3.2.3 ports: **moai**, **reactor** and **bloodmoon** synths, **rackverb** FX; stepped FX knobs.

### Changed
- **Audio core**: the output stage, master EQ, instrument mix, decimator and master section run as op1r code in L1
  (bit-exact with the original, checked per block during development), most of them faster (master EQ −5 %,
  decimator −61 %).
- The settings, USB out, scale and FX routing pages use the OP-1's own font.
- Tape: incremental saves while recording (keys and screen stay responsive).
- Resource monitor page 5 also shows the STEFAN engine (`fr`).
- L1 changes are applied at boot instead of in the encrypted image.
- Boot screen version: `op1r 63`.

## 2026-11-10 14:45 — op1r 62

Output `ca5f43be5bd62918f8a062d39e2c4b259efe5ff7ffb6c28e353f527976ca27c4` (all plugins)

### Changed
- **Faster boot**: about 9.8 s → 4.9 s (measured on an OP-1). Screens are prepared when first shown, or in the
  background in the first seconds after boot, instead of all at boot; the preset lists load with fewer copies.
  The first opening of a large page right after power-up can take a moment.
- **Pulse sync page** (tempo page **T2**): the tempo from the pulses, a pulse lamp and beat dots, the pulse level
  against the trigger, and the settings: rate (blue), start auto / manual (green), edge rise / fall (white), level
  auto / 1–6 (red). The input is muted while following, only line in or USB audio in are listened to, and the tempo
  page shows `midi` / `ppq N` while a clock comes in.
- **Pulse sync on one channel**: **Shift + red** on the pulse sync page picks both / left / right. With one channel
  the clock comes from it and the other channel stays the input's audio (heard, recorded, input engines).
- **Help**: the screen under the help overlay fades out fully again (it stopped part-way on still screens).
- Resource monitor: pages 7–10 show the boot times.
- The still-artwork cache of the illustrated pages now works as in Hundekraft's kennel (the shared page is never
  changed while drawing).
- Boot screen version: `op1r 62`.

## 2026-11-10 09:13 — op1r 61

Output `05e2692be2c5897290b11c9964699fc04fc0500ef39ea28a4161cc2d8e650e9b` (all plugins)

### Changed
- **Less CPU for Hundekraft's illustrated pages** (mbira, wavetable, taffy, juni, juni chorus, pew, hail, stutter):
  their still artwork is now drawn once and kept, only the moving parts are drawn each frame. mbira with a note
  playing: about 42 % → 17 % of the CPU, wavetable 53 % → 30 %.
- **in a room** (thanks ultralazr): a tempo-synced loop no longer goes silent at a slower tape speed or tempo (at 25 %
  tape speed a 1 BAR loop restarts every beat); a free loop's level no longer dips at the seam; the LOOP page says
  `LO-FI` (was `11K`) and `1 BAR AS 1/2` (was `LONG`). Free loops now go up to 7.6 s (above 3.8 s at the lower
  11.025 kHz quality). **Saved sounds with a free length above the default 2.6 s now record longer loops.**
- Boot screen version: `op1r 61`.

## 2026-11-09 14:56 — op1r 60

Output `458d78c5b9bc2ffa232a47e3a6a9e4c0d2cf85db0ca92f39180b7a3f255c16bb` (all plugins)

### Changed
- **granular 0.10.0** (thanks displayname808: the Opus 2 granular+ mod, ported back to op1r): six grain shapes
  (Shift + green), pitch ±24 semitones (Shift + blue), sample gain (Shift + red), grain size synced to the tempo
  (Shift + white press, saved with the sound), **freeze** (red press: released notes keep sounding), longer grain
  lifetimes, a faster grain loop. Old granular sounds load as before. One plugin file, no extra tool plugin: if you
  installed the separate `granular_ctl.op1p` from the port, it does nothing now and can be removed.
- granular page: brighter waves, the sample shown as solid bars, a solid start marker.
- **OP-1s with the smaller screen (rev 2, FE):** the screen drawing of op1r 59 assumed the larger screen and could
  write past the end of the picture memory on the resource monitor; the FX list text now lines up on every screen.
- For plugin developers: synth engines can get key events, a service call and Shift pages on all four knobs
  (`op1_engine_ext_t`, plugin.json `"engine_ext"`; see the SDK).
- Boot screen version: `op1r 60`.

## 2026-11-09 14:06 — op1r 59

Output `ead28745e4f61d457acf11df272621bdaa09f3c0544d516cb7fe742ababdbd1b` (all plugins)

### Changed
- **The screen is no longer redrawn when nothing on it changes.** Each frame still runs every page's code (animations
  keep their timing), but an unchanged picture is not drawn again. Idle pages need far less CPU: the synth (sampler)
  page drops from about 59 % to 20 % of the CPU, tape / drum / mixer / lists to about half. Animated pages (tape
  playing, a moving playhead) draw every frame as before. A change after an idle moment shows one frame (17 ms) later.
- **Resource monitor:** draws its labels and frames once and only redraws the bars and values (about 3–9 % instead of
  15 % on the OP-1). Its CPU value now jumps more, as it measures the cheaper frames too.
- For plugin developers: screens can declare which areas change (`op1_screen_regions`, opt-in, see the SDK); existing
  plugins are unaffected.
- Boot screen version: `op1r 59`.

## 2026-11-08 19:22 — op1r 58

Output `d58aa23813c0a7c1ed7913d2cc05b488b1e701cc20eebf42ef99290f5d51e4e0` (all plugins)

### Added
- **Master LFO** (after Hundekraft kennel 3.2.2): Shift + mixer, T4 shows it; T4 again switches it on / off. Shift +
  T4 picks the type (quad or pond). It modulates the master FX knobs (and on quad the other LFOs). T3 on its page shows
  the master FX, T4 leads back.
- **Input engines** and **amp** (from kennel 3.2.2): a synth engine that plays the audio input (line / mic / FM radio)
  through its own sound. T2 shows a tuner page with the input gain.
- **FX groups:** in the FX list (Shift + T3), white picks a group (reverb, delay, granular, modulation, dynamics,
  rhythm, character), the list shows only its FX. The group name is under the number on the left. The list opens on
  "all". The list starts at a third of the screen, wider, full FX names (no longer cut at 13 letters), the scroll bar
  at the right border.
- **Instrument groups:** the same in the instrument list (Shift + T1): analog, digital, keys, pad, model, sample, weird.
  Green moves the presets column (white did the same before).

### Changed
- Boot screen version: `op1r 58`.

## 2026-11-08 14:04 — op1r 57

Output `36247ce8c758b2b6863b91599694aadca242e7d6a78bf7d66632b2e04499a2bc` (all plugins)

### Fixed
- **Synth engines ran at twice their design speed** (thanks Hundekraft, issue 36): the OP-1 renders voices at
  88.2 kHz, not 44.1 kHz, so envelopes, LFOs and decays ran 2x fast and filters sat an octave high. Fixed in
  supersaw, fmbell, blot, mixtur, arc, granular, aether, brassophone, dddd, vapora, drum+, sampler+ and the 10
  Hundekraft synths (updated to kennel 3.2.2). Checked on the OP-1. **Saved sounds with these engines sound
  different** (slower envelopes and modulation, darker filters), as they were designed to.
- **quad LFO** rates were 2x too fast on per-voice and tempo-synced LFOs; they now match the screen (a synced 1/4 at
  120 BPM is 2 Hz). Smoothing no longer stops short of the target.
- **Sequencers, drum mode:** sequenced drum pads played sharp (pad k sounded k semitones up); they now play at the pad's own
  pitch (euclid, dots, oracle, peal, grids, chord).
- **Sequencers, USB MIDI:** a USB MIDI note was recorded / played an octave off when the synth octave was not 0
  (dots, euclid, oracle, peal, grids, chord).
- **ente:** the attack now ramps the gain reduction in, no click on every duck at slow attacks.
- **FX2 aux:** with every send at 0, FX2 no longer processes the whole master.
- **blot:** the first note after switching from another engine no longer clicks or sticks.
- **Tombola:** balls no longer fall out of the hexagon after slow screen frames.
- **sampler+:** the sample browser closes when T1 is left (T2 knobs no longer dead).
- **Hollow Saint and juni** are built with their compiler flags (plugin.json "cflags"): Hollow Saint's CPU savings.
- **stutter:** beat length from the beat clock.

### Changed
- The **fox** LFO is removed (it was not in the LFO list). Sounds saved with it load with a silent quad LFO.
- Boot screen version: `op1r 57`.

## 2026-11-06 15:12 — op1r 56

Output `4941bda1b196407776df52f9f1a694f2b8849ec6717574c619aa0ab2f38f3a6e` (all plugins)

### Added (from Hundekraft kennel 3.1.4, thanks!)
- **Synth engines:** juni (early-80s poly), pew (drawbar organ + rotary), elg (detuned saws), hollowsaint (haunted
  hurdy-gurdy), wavetable, taffy (phase distortion), monolit (3 oscillators + ladder), mbira (thumb piano), eva
  (space choir), sid (C64 SID 8580 voices, after cRSID).
- **FX:** juni_chorus (ensemble chorus, stereo), father (ambience reverb, stereo), hail (granular, after Mutable
  Instruments Beads), washer, snowglobe, stutter (beat-locked), sister (cathedral reverb).
- Sounds made on Hundekraft with wavetable, taffy, pew, washer or snowglobe load with them.
- Plugin SDK: kennel's L1 pool (`op1_l1_claim`, `op1_l1_claim_state`, `op1_l1_sine_quarter`; 8 KB for the synth
  engine), `OP1_PRESS_PAGE_SEMI` (FX pitch page), `OP1_PRESS_PAGE_STEPS(n)` (engine page-2 selector),
  `op1_preset_trim`, `op1_fx_stereo_t`.

### Fixed
- **Plugins beyond the 32nd file were silently not loaded.** Up to 96 now; any over the limit show as refused on
  the resource monitor.

### Changed
- Boot screen version: `op1r 56`.

## 2026-11-06 14:16 — op1r 55

Output `07f30a954c1e929cc8c5c05c83b24ffa032beaa34daa2335f6ab3561f4ec6b3c` (all plugins)

### Changed
- **Engines and FX that use sine waves need much less CPU**: the firmware's sine table now sits in the OP-1's fast
  internal memory (unused by op1r: it held the Lander game's sounds). fmbell with 6 voices: about 12 % -> 6 % of the
  time; supersaw, aether, blot, brassophone, granular, tape, the quad LFO and others gain too. Sounds are unchanged
  (the same table values).
- Plugin SDK: `op1_sin(k)` (sin(2 pi k / 8192)) reads the fast copy; use it instead of `OP1_SINE_TABLE[...]` in audio
  code. Plugins built with it need op1r 55.
- Boot screen version: `op1r 55`.

## 2026-11-06 12:19 — op1r 54

Output `8e934d20d0739b75a4c1fa31658daed32929f5e13b3c6c5c8c5964166e2f221a` (all plugins)

### Fixed
- **Crashes when a sound is saved or its type changed while it is edited** (e.g. a sampler preset, then sampler+):
  the background job that writes a sound out could be interrupted by edits to the same sound. op1r's edits now wait
  for such a job, and sampler+ saves the sound before the screen updates. (After Hundekraft kennel 3.1.4.)
- **More than 42 sampler presets no longer lock the OP-1 at boot**: the presets over the firmware's limit are
  skipped (they stay on the device, untouched).
- **Disk mode with many sampler presets** no longer stops with "missing source file" (a file handle per preset was
  never closed).
- Plugin SDK: `op1_patch_wait()` before changing a sound's JSON from a screen / knob handler.
- Boot screen version: `op1r 54`.

## 2026-11-06 11:37 — op1r 53

Output `e52bc73752cd87d6f323520eaae47238583fe372f6364e5f1b57bde5309a78ff` (all plugins)

### Added
- **pond** LFO: four species competing for one pond (a chaotic Lotka–Volterra system), four outputs with their own
  amount and target, a chaos knob from a gentle regular swing to irregular booms; the screen draws the system's trail
  in the colours of the leading species.
- **quad** LFO: **lorenz x / z** waveforms (the Lorenz attractor, smooth and never repeating) with a chaos setting
  (R28 … R14, Shift + blue).
- **tape** FX page 2: blue press **heads** (1, 2, 3, dotted, swing), green press **mix**; white turned past the
  longest time **syncs** the echo to the tempo (1/16 … 1/2), the dial turns into a window with the division. Older
  tape sounds play as before.
- **Easy bounce** (by Anthony Berg): Shift + lift all tracks, then **Shift + drop** sums the four tracks onto the
  selected track.
- **Crash screen**: the error screen adds the op1r version, the stack pointer and the code addresses on the crashed
  stack (plugins by name + offset), so a photo of it tells us where a crash happened.
- Plugin SDK: `OP1_PRESS_EXTEND(n)` (a knob that steps a saved value past the top of its range),
  `op1_knobs_shown()` / `op1_page2_live()` (page-2 values as the LFO modulates them).

### Changed
- Plugin screens show page-2 values moving with the quad LFO (dddd, ENTE, nostromo, in a room, …).
- LFO targets in the pond / quad screens: `inst` / `fx` with a coloured dot (two dots = page 2); triplets in
  lowercase (`1/4t`).
- FX page-2 values no longer go below 1 (0 means "unset" in older sounds).
- Boot screen version: `op1r 53`.

## 2026-11-05 14:42 — op1r 52

Output `143f587ee27ebb151eea729166812a6084a88e08af9ed7560b0d45dfd0b70147` (all plugins)

### Added
- **ENTE** FX plugin: a sidechain compressor. Red picks the source (one entry per click, wraps): self, a tape track
  t1–t4 (before the fader, so a muted "ghost kick" track still triggers), tape, the input, inst (master: the live
  instrument) or beat 1/1 … 1/16t (pumps on the tempo, no audio needed). Blue thresh, green ratio, white release;
  press for attack, makeup and a sidechain high-pass. Stereo on the master with one linked gain; works with the
  master FX source routing. The screen is a rubber duck that gets squeezed flat.
- Plugin SDK: `op1_sc_source()` gives plugins this block's tape tracks, tape mix, input or instrument bus; FX list
  knobs (`OP1_PRESS_LIST(n)`: one entry per click, wrapping).

### Changed
- **blot**: the filter is now the TB-303 ladder of Open303 and the accent decay follows the decay knob (by Serhii
  Tonkoshkuryk).
- Coarse synth engine knobs (dddd's source) now change on every encoder click, not every second one.
- Boot screen version: `op1r 52`.

## 2026-11-05 12:32 — op1r 51

Output `e801a5dad7fa8a0142efa558e8008a656fc1ddac979c6bb26b018503bbca5c5a` (all plugins)

### Added
- **MIDI CC control, reworked**: two groups on their own channels, set on COM → OP-1 with Shift held: green KEYS CH
  (key and encoder CCs, default the OP-1's channel), white PARAM CH (sound / mixer parameters, default off), red
  FEEDBACK (the OP-1 sends the same CCs when you press keys or turn knobs). New parameter map: synth and drum engine,
  envelope, FX and LFO knobs including plugin page 2, the drum target pad, master FX, track volume / pan / mute, aux
  FX sends and the tape input level (list in the README). The COM panel is wider to fit the three settings.
- **quad LFO**: targets on the page 2 of plugin engines and FX (blue / green / white), shown with two dots `:`,
  right after the page-1 knobs in the target list.
- **FX2 routing for every master FX**: instrument / aux source and the mono tape output now also work with the stock
  master FX (delay, grid, punch, phone, spring, nitro, cwo), not only with FX plugins.

### Changed
- MIDI CC numbers: the old synth CCs 53–60 / 72–79 and the mixer CCs 106–118 on the OP-1's channel are replaced by
  the new map on PARAM CH (off by default: turn it on to use parameter CCs).
- Boot screen version: `op1r 51`.

## 2026-11-04 17:24 — op1r 50

Output `1c3f9a475cc76c37410a6749419ef35597fc34152597341aa79309dd2e486a59` (all plugins)

### Added
- **Pulse clock in**: the OP-1 follows an analog / modular clock on the input jack. Tempo page: green on a follow
  mode (SYNC, or PO SYNC with the link), **Shift + white** selects PPQ 1 / 2 / 4 / 24 / 48 (one step from MIDI goes
  to 4; MIDI = stock). `PPQ 4` is shown above the sync box with a dot per detected pulse. The first pulse starts the
  OP-1 like MIDI start, 2 beats without pulses stop it, the tempo follows the pulses and sequencer steps are spread
  evenly between them; MIDI clock is ignored meanwhile. Measured from a computer's headphone output at 4 PPQ: 120.000
  bpm at 120, timing jitter about 0.5 ms. Use an attenuator for 5–10 V modular clocks.
- `tools/pulse_clock.py` (op1r-src): test pulses at any tempo / PPQ from a computer's headphone output.

### Changed
- Tempo page: the PO graphic (PO SYNC while no clock arrives) is drawn at 80 % to make room for the PPQ line.
- Boot screen version: `op1r 50`.

## 2026-10-30 16:27 — op1r 49

Output `cd589fa7ae159ea0bccd6afc32182b70cda5138655ce7ba9a4189a55fa31c597` (all plugins)

### Changed
- **Tape recording no longer slows the OP-1 down.** While recording, the firmware saved the clip under the playhead
  to flash on every main-loop pass (~80 times per second), so keys, sequencers and tape loading lagged. A clip that
  was saved less than a second ago is now held back until recording moves on or stops; 6x fewer flash writes. Normal
  power-off saves everything; a sudden power loss while recording can lose up to 1 s.
- **Less idle CPU:** the file system's background cleanup ran about 250 times per second with nothing to do; now at
  most 10 times per second.
- **Resource monitor:** bottom line pages 5 and 6 (turn blue) show the stock audio stages: whole block, master EQ,
  output stage, decimator, tape, and the other stage timers (5 = synth FX).
- Boot screen version: `op1r 49`.

## 2026-10-29 21:36 — op1r 48

Output `b5b45d27d3f4668597a667239b143f3a49c1418b6e093340ca7d7a013d2e35c8` (all plugins)

### Added
- **blot** (synth plugin): TB-303 style acid bass — saw to square into a resonant 4-pole ladder, decaying filter
  envelope, accent (velocity 100 and up). Blue cutoff, green resonance, white envelope mod, red decay; Shift + turn:
  waveform, accent amount, drive. Its screen is an acid house smiley whose eyes, grin, mouth and drips follow the
  knobs and the notes, with the values below. Runs as hand-written Blackfin code.
- **Keyboard velocity**: settings page (clock / card + T3), green VELOCITY 1–127. Notes played on the OP-1's keys
  use it (also MIDI out and the MIDI recorder); default 127 as before.
- **dots: synth engine locks** (by **Anthony Berg**): SY1–SY4 lock knob 1–4 of the synth engine per step, like the
  FX locks (synth mode).
- Plugin SDK: synth engines can put their second knob values on **Shift + turn** instead of a page.

### Changed
- Boot screen version: `op1r 48`.

## 2026-10-29 12:20 — op1r 47

Output `68626bf78b8d04139c3cc411f88ffa5911eda713c227b01a99989f7d51e31c9a` (all plugins)

### Added
- **vapora** (synth plugin, by **AiAAAA**): six-voice PADsynth pads with two detuned playback heads per voice and
  14 characters. Blue morph (press: character), green thickness (press: interval), white brightness, red motion
  (press: speed). Its screen is an ocean under a starry sky with seven suns; notes ripple the water, Shift shows
  the values. 15 factory presets are in op1r-src (`synth_sdk/plugins/vapora/presets`).

### Changed
- Less CPU for several plugins, with the same sound sample for sample (by **Hundekraft**): hand-written Blackfin
  code for **nostromo**, **granular**, **brassophone**, **arc**, **mixtur** and parts of **clouds**; a faster
  **reverb** loop; **dddd** and **granular** built with stronger optimisation. Starting **reverb** and **clouds** on a
  slot costs less.
- Boot screen version: `op1r 47`.

## 2026-10-26 20:45 — op1r 46

Output `f11c291d0e17e587a0a1b7e6c36e134a580305c64ce6688dc34bc563b038ace3` (all plugins)

### Added
- **nostromo** (FX plugin, by **Lewis-Clayton**): a Dattorro plate reverb as room, plate or hall, with the Chase
  Bliss CXM 1978's controls: mid decay and bass (two RT60s, 0.34 … 10 s), treble decay, pre-delay (0 … 500 ms), mix;
  page 2: clock (HIFI 44.1 kHz / STD 22.05 kHz with Lexicon 224-style 12-bit converters / LOFI sample and hold at
  22 … 2.8 kHz) and 27 programs (type × diffusion × tank mod). Its screen draws the impulse response, with the
  Nostromo from Alien riding the tail.

### Changed
- Fewer flash writes: knob changes on a sound are saved once, 1.5 s after the last turn or on a key press, instead
  of on every step; the plugin map is no longer rewritten at every boot.
- Boot screen version: `op1r 46`.

## 2026-10-22 13:30 — op1r 45

Output `144c8f0ae8d39ac1f175f48323ea4796e16ad3743c0ec1c8afcfeea5b84a229a` (all plugins)

### Fixed
- **USB disk mode** ends again when the computer ejects the disk (rescan / sync / restart after copying files):
  the MIDI automation used the same internal key event as the eject (by **Hundekraft**).
- **grids**: the keys are taken only on the grids page, elsewhere they play as usual (by **Hundekraft**); a key held
  while the octave changes no longer stays in the notes.
- **dddd**: releasing the lowest key while others are held hands the wall on at once instead of fading out with
  the release for about a second (by **Hundekraft**).
- **scale mode**: no more stuck notes when keys and the arpeggio / endless sequencer play at the same time; MIDI
  sequencer tracks with output S play back correctly in *white keys* mode.
- Scale, FX2 and settings pages save once when you go on, not on every knob step (less flash writing).

### Changed
- Boot screen version: `op1r 45`.

## 2026-10-21 16:00 — op1r 44

Output `737e8a8402f72916db7f765f12c44266bd4e912e172fc7e01ecfaf8804022826` (all plugins)

### Added
- **dddd** (synth plugin): harsh noise, paraphonic (first key = pitch, more keys add), source / feedback / destroy /
  hands, limiter, wasp screen.
- **FX2 routing** (Shift + mixer, T2): the master FX processes the master (stock), the **instrument** only or an
  **aux** bus fed by per-track sends; output **stereo master** or **mono tape** (recorded on the selected track, its
  own send muted in aux mode). The track VU meter shows the recorded signal. Mixer T1 with aux: a send knob under
  each pan knob, encoder press switches the track between aux (default) and pan, Shift + turn sets it; only the
  selected controls light up with Shift. Plugin FX on the master; no extra CPU with source master.
- **scale mode** (clock, T4): root, 12 scales, snap / white keys / mute, for the keyboard and the stock sequencers
  in synth mode (MIDI out included); off in drum mode and while a sequencer plugin (euclid, dots, chord, grids …) is
  selected.
- **sampler+**: Shift + T2 play mode page (play mode, portamento, cutoff / resonance, envelope / velocity → cutoff).

### Plugin API
- Synth: coarse knobs (plugin.json `"coarse": [k]`): the knob turns in 8 steps.

### Changed
- Boot screen version: `op1r 44`.

## 2026-10-20 11:30 — op1r 43

Output `8094f780801a06c80bf89a61aefd15de79fb266c766a1d02f6ed2e911691f0d3` (all plugins)

### Added
- **grids** (sequencer plugin): a port of Mutable Instruments Grids (Emilie Gillet), bit-exact with the module's
  pattern generator. X / Y move through a map of drum grooves, white = fill of the selected part (press: next part),
  red = chaos (press: play / stop); Shift: swing, 1/16 or 1/32 steps, pad / note, accent amount. Drum mode plays
  pads, synth mode the held keys (or three stored notes). Stopped until red press.
- **brassophone** (synth plugin, by **nvmsocool**): brass from a phase-warped sine; blue / green set the timbre's
  start and envelope sweep, white / red the vibrato that fades in on held notes; the envelope also bends the pitch.
  Animated horn screen.

### Changed
- **clouds**: up to 20 % less DSP work for the same output, sample for sample (by **Hundekraft**: grain envelope
  and read fused, grain set-up per block, cheaper diffuser and reverb).
- Boot screen version: `op1r 43`.

## 2026-10-19 16:40 — op1r 42

Output `253b55c4f6b83e1ccd7abdac2c9d37360c700c145306e0af06db3d1c57553cdc` (all plugins)

### Added
- **steve** (FX plugin): Steve Reich's phase process. White press captures a loop of what the FX hears (synced lengths
  start on the next beat); 2–4 copies play it and drift apart (*It's Gonna Rain*, *Come Out*: blue = drift, −2 … +2 %)
  or move one unit at a time and lock (*Piano Phase*: blue page 2 = transition speed, green page 2 = loops held per
  unit). Green = loop length (free or 1/4 beat … 2 bars), white = copies, red = mix, red press = freeze, Shift + white
  press = back to unison. On the master it plays in stereo: A left, B right (use headphones). The screen shows one
  rabbit per copy hopping along at its playhead. Loops: 2 s as synth / drum FX, 8 s on the master.

### Changed
- Boot screen version: `op1r 42`.

### Plugin API
- FX: optional `render_stereo` (plugin.json `"stereo": true`): the master position gets the mix's own left / right.
- Plugins may now use up to 2 MB each (4 MB together) of static memory.
- `op1_dbg()`: debug prints for op1emu (empty on the OP-1).
- The FX plugin files of this version need op1r 42 (`steve`; the others load on older versions too).

## 2026-10-19 13:30 — op1r 41

Output `36c9b3a6ed5527da54a4ea6443e821f79673d380d0358b67c3cbcffa3c50915b` (all plugins)

### Added
- **chord** mode (sequencer plugin `chord`): one key plays a chord, on every screen while the sequencer is on.
  Chord type (fixed) or chords stacked from a key and scale, voicings (close, inversions, drop 2, spread, bass note),
  strum (off … 1/8 beat, up / down / random), drum mode plays the chord's notes as pads. Chord names say `min`
  (`Dmin7`): the OP-1 font has capitals only.
- **granular**: sample browser on white press (the sampler presets, as sampler+): the loaded sample goes into the slot,
  the slot stays granular.

### Changed
- **granular**: values instead of dials (position in s, size and spray in ms, density and page-2 gain in ×), `file`
  above the white bar; the grains of a finished note no longer stay on screen.
- **sampler+**: its sample browser is now part of the firmware (one browser for sampler+ and granular). The sampler+
  plugin of this version needs op1r 41.
- Boot screen version: `op1r 41`.

### Plugin API
- `OP1_PRESS_BROWSE`: a synth engine's press opens the sample browser (engines that play the slot's sample).
- `op1_key_played()`: a key a sequencer plugin consumed, for the MIDI recorder's input I.
- The sample browser functions `sb_*` (sampler plugins).
- Line / fill styles are per SVG element (`op1_node_line_rgba`): recolour every element of a shape.

## 2026-10-18 01:00 — op1r 40

Output `7a2cf1950e70429b8442c9f286024d1553b4b9752b057c829d7a888f82fa8c87` (all plugins)

### Added
- **in a room**: crossfade at the loop boundary (white page 2, off .. 93 ms): the loop's end runs into its start
  instead of fading both ends to silence.

### Changed
- Less audio load per voice: the sampler+ envelope hook is skipped unless a sampler slot is current (op1r 38 ran it
  for every voice of every engine).
- **reverb**: no internal clipping with loud input and a long time (more headroom, soft limit at the output); dials in
  knob order TIME / TONE / DIFFUSION.
- **in a room**: the first sample of a capture is no longer half level.
- Boot screen version: `op1r 40`.

## 2026-10-17 23:00 — op1r 39

Output `321a962df935d98292be1c48638f88b76f9b661f2ea0d55e1a1e61edbc009766` (all plugins)

### Changed
- **randomiser**: no click when the sound changes: the instrument fades out for a few ms, the new sound is set while
  silent, then it fades back in (drop / lift now run from the main loop).
- **aether** has a new screen (graphics by DAN76/Rackes): a satellite dish that turns with the tilt (front / back = up / down, side = around);
  dials and sliders show the knobs and page-2 values (the inactive page dimmed), green arcs = timbre (shaking while a
  note plays), the dotted signals follow the note's envelope, stars follow the knobs.
- **in a room**: no click at the loop boundary (a new generation's level ramps in; synced loops restart without a
  repeated sample).
- **reverb**: screen file 76 KB → 34 KB (skulls and fire recoloured instead of stored 5 times); their brightness now
  follows the knobs smoothly.
- Boot screen version: `op1r 39`.

### Plugin API
- `OP1_VOICE_ENV`: the stock envelope (T2) of the voice being rendered, for timbre modulation inside `render`.
- `op1_inst_fade()`: fade the instrument out / in around a sound change (tool plugins, main loop).
- `op1_node_line_rgba()` / `op1_node_fill_rgba()`: recolour an SVG node at runtime.
- Plugin kind `tool` in the patcher and the web patcher.

## 2026-10-17 19:15 — op1r 38

Output `cb53d987fc09e1954cc01eeac3cb7a3f07bbd38968d9367f0dc83552dd2babd0` (all plugins)

### Added
- **sampler+** (`samplerplus` plugin, by pcppcp): new synth type `sampler+` (Shift + T1). The stock sampler's
  sound and presets plus loop crossfade, ping-pong, loop in release, pitch envelope, drive, random start,
  velocity → start, reverse, tempo sync (region / loop = 1/4 … 8 bars, repitched), a sample browser (T1 white press)
  and an envelope + filter page on T2 (as drum+). Uses the stock sampler's render where it can (6 voices with
  ping-pong and crossfade ≈ 23 % audio time on the OP-1). Without the plugin the sound plays as the stock sampler.
- **randomiser** (`randomiser`, by Lewis-Clayton), the first **tool plugin**: Shift + drop on a synth page makes a
  random variation of the sound (knobs, envelope, FX, LFO; engine kept), Shift + lift goes back, Shift + drop
  forward again; original + 6 variations per slot.
- Plugin kind `tool` in the patcher and the web patcher.

### Changed
- **Resource monitor**: the audio bar shows instruments / envelopes / custom FX / rest; the blue knob steps through
  detail pages (audio split, voices, plugins, disk).
- **Sample editor**: tapping synth or drum alone closes it and goes to that mode.
- **MIDI recorder**: the track separator lines run along the whole tape and stay continuous while scrolling.
- Boot screen version: `op1r 38`.

## 2026-10-16 16:30 — op1r 37

Output `b3f7bfc8ce5e8f489a396c2e35368c4dc385056746b06a319526735f8deb1ee6` (all plugins)

### Changed
- **clouds** uses less CPU: about 17 % fewer cycles per block on the OP-1 (350 000 → 290 000), same sound
  (bit-identical output). The diffuser, reverb and gain multiplies no longer go through 64-bit arithmetic.
  Only the plugin file changed: with op1r 34 or newer, reinstalling `clouds` from the web patcher is enough.
- Boot screen version: `op1r 37`.

## 2026-10-16 12:45 — op1r 36

Output `42748a37992148e1e9c2b35d5f235818df568d6089a4522c9cc332e9c8b2ea2d` (all plugins)

### Changed
- **drum+ is a plugin file** (`drumplus`, selectable in the web patcher, installed / removed without a firmware update).
  Without it drum+ kits play as normal kits and keep their drum+ settings, which come back with the plugin. Install
  the whole firmware (with the plugins), not only `OP1_vdk.ldr`, or drum+ is missing.
- The hidden **Lander** game (synth + drum + tape + mixer) is removed: its screen and physics world are no longer
  built at start-up, about 190 KB more free memory and a slightly shorter start-up.
- Boot screen version: `op1r 36`.

## 2026-10-16 12:00 — op1r 35

Output `478934c300c14f0941c4eaeecc9caad33e5e4b8938ff90450edb69d0b448da8b` (all plugins)

### Added
- **MIDI sequencer** (opt-in on clock + T2, green **MIDI SEQ**, off by default): SEQ + TAPE opens a 4-track MIDI
  recorder synced to the tape (position, play / stop, loop, tape markers). Per track input (keyboard, stock
  sequencers, USB MIDI channel) and output (instrument, stock sequencer, USB MIDI channel); REC held / latched
  recording of notes and CCs; scissors selection, lift (Shift: all tracks, playhead jumps to the first note), drop.
  One song file; while off, SEQ + TAPE is stock and the sequencer does no work.
  From stop, REC held or Shift + REC waits for the first note, which starts the tape (recording stays on until
  STOP); REC held + metronome counts in first. Quantize (Shift + blue: off, 1/4 … 1/32, 1/8T, 1/16T, one grid
  per song): a take snaps when it ends, Shift + blue press quantizes the selection. Idea by **ultralazr**, thanks!
- **Sequencers as plugin files**: euclid, dots, oracle and peal are plugins now (selectable in the web patcher,
  installed / removed without a firmware update). A sound whose sequencer plugin is missing loads with the pattern
  sequencer instead of stopping the OP-1.
- **MIDI CC synth automation** of the current synth slot (absolute, stored in the sound like a knob turn): CC 53–56
  engine knobs, 57–60 envelope, 72–75 FX knobs, 76–79 LFO knobs. Recorded CCs in the MIDI recorder play back into them
  on tracks with output I (output S ignores CCs, output M sends them out).

### Fixed
- A sound with a missing effect or an LFO the OP-1 doesn't know stopped it at start-up ("Invalid synth patch …
  error 22 / 25"); such a sound now loads with the filter / tremolo, switched off.
- drum+: switching a pad back to gate saved a value the OP-1's own check rejects, so the kit stopped the OP-1 at the
  next start ("Invalid drum patch … error 12"). Gate is now saved with a value it accepts, and kits saved with the bug
  load again, still on gate.
- MIDI recorder: after switching from the recorder to the sequencer page the white encoder and REC kept going to
  the recorder.
- MIDI recorder: with the loop on, the loop start stays in memory (no reload at the wrap).
- MIDI recorder: the loop start marker stays visible when the loop is off (as on the tape screen).
- **"Bad" storage growing** in the FILE box: while recording, the tape save wrote audio that was still changing,
  YAFFS's read-back check then failed and retired a good flash block. Saves now go through a copy, so no more good
  blocks are marked bad (blocks already marked stay bad).
- **Quad LFO** kept running (and moving its sliders) while the LFO was switched off; it now does nothing until it is
  switched on again.

### Changed
- Boot screen version: `op1r 35`.

## 2026-10-15 14:51 — op1r 34

Output `49ce1f5977a0690f0dac42896d3c853c33023a0bf09b3a1bd70cfa58ab6df195` (all plugins)

### Added
- **Synths and effects are plugin files** (`plugins/<name>.op1p`), loaded by the firmware at boot: supersaw, fmbell,
  granular, mixtur, arc, aether, tape, clouds, reverb, palme, in a room. They keep their numbers, so existing sounds
  still use them. Sounds find a plugin by name, so they also work after it was removed and installed again.
- Web patcher: choose which synths / effects go into the firmware file; **Connect OP-1** (op1r 34 or newer) lists the
  installed ones and installs / removes them over USB MIDI without a firmware file. Own plugin files (`.op1p`) can be
  added (only from people you trust). The list shows each plugin's author (`author` in `plugin.json`, stored in the
  plugin file).
- `patch_op1.py --plugins a,b|all|none` (replaces `--without`); `op1push.py --list` / `--delete` (op1r-src).
- Safety: if a boot with plugins does not reach the UI, the next boot skips all plugins once.

### Fixed
- A sound whose effect no longer exists loads as filter instead of locking the OP-1 at boot.
- SysEx update: creating the staging folder could fail (wrong `mkdir` entry); `op1push.py --files OP1_vdk.ldr` now
  also sends the synth / FX list (`op1_factory.db`).

### Changed
- Boot screen version: `op1r 34`.

## 2026-10-15 11:15 — op1r 33

Output `64c7f9ddd96ed5a5111fe6caa289734a65af8819294aaf0c947ef3dcf0ecc1a0`

### Added
- Synth engine **aether**: a tilt theremin using the OP-1's motion sensor. The key sets the note; tilting forward /
  back bends the pitch, raising the right side fades the volume, shaking adds vibrato. Blue pitch range (1–24
  semitones), green timbre, white vibrato, red volume tilt; presses: dead zone, tilt for the full range, vibrato
  rate (a dot under the bar). Mono / legato / portamento: the stock play modes.

### Fixed
- SysEx update (web and `op1push.py`): your sampler slots, settings and tape (`drum_N.raw`, `synth_N.raw`,
  `op1.db`, `tape.db`) are never sent; the synth / FX list (`op1_factory.db`) is always sent with a new firmware.

### Changed
- Boot screen version: `op1r 33`.

## 2026-10-15 09:30 — op1r 32

Output `87ad2ccb3b65cc41cde2f1aff6d841bb30555bfdf36c081d887c9d0ca8c4a215`

### Added
- Web patcher: **Update over USB (SysEx)** button when a connected OP-1 runs op1r with SysEx update (Chrome / Edge,
  Web MIDI). Sends only the files that differ; the OP-1 asks before anything is applied (T1 restart, T2 cancel).
- SysEx update: the OP-1 reports file sizes and its firmware version, so only changed files are sent
  (`op1push.py --force` sends everything).

### Changed
- Security: while the update prompt is shown, MIDI key events (CC control) are ignored: only a physical T1 press
  confirms. The prompt shows **NEW FIRMWARE** when the main firmware is replaced.
- Boot screen version: `op1r 32`.

## 2026-10-14 20:45 — op1r 31

Output `b79949491d19ec803d71f9e76d154689556669d4af8f000ec96d39834484e180`

### Added
- Synth engines **mixtur** (Mixtur-Trautonium subharmonic organ) and **arc** (Duddell's singing arc); FX **palme**
  (Ondes Martenot diffuseur) and **in a room** (Lucier's *I am sitting in a room*) (ultralazr).
- Sequencers **oracle** (geomantic shield chart) and **peal** (change ringing) (ultralazr).
- Firmware update over USB MIDI SysEx (`tools/op1push.py` in op1r-src): files are staged while the OP-1 runs and
  applied after a restart (T1 restart, T2 cancel); the boot area is never written.

### Changed
- Plugin tables indexed by order, gaps allowed (plugins/ORDERS.md) (Hundekraft).
- supersaw, fmbell: output 6 dB lower so chords don't clip the synth bus (Hundekraft).
- drum+: the type browser opens on DRUM+ for drum+ slots, user kits open on DRUM.
- Boot screen version: `op1r 31`.

## 2026-10-14 08:20 — op1r 30

Output `047d37d46fb98c81a871018efd834872fb56a047972dcf62e1816e96205aeada`

### Added
- **drum+**: a second drum instrument on the same kit (sample, pad regions). In drum mode, Shift + T1 → **DRUM+**
  keeps the current kit and adds per-pad sound design; choosing a kit or DBOX returns to the stock drum.
  - **T1 play**: blue pitch (stock) / Shift fine tune / press reverse; green pitch envelope / Shift glide time /
    press playmode (gate, one-shot, loop); white retrig 2–8 hits / Shift rate (1/8 … 1/64, tempo-synced) / press
    choke group 1–4; red drive / Shift volume (stock) / press mono.
  - **T2 envelope and tone**: blue attack / Shift velocity → pitch / press envelope on-off; green decay / Shift
    humanize (random start and level) / press linear-exp; white release / Shift resonance / press filter (LP, HP,
    BP); red cutoff / Shift velocity → cutoff / press velocity → start.
  - The pages draw the pad's waveform with the envelope, pitch envelope, retrig hits and filter over it.
  - Settings are stored in the kit (`"op1r"` key of the drum patch); a stock OP-1 loads such a kit as a normal drum.
    Pads without settings sound exactly as the stock drum.
  - CPU: a fully loaded drum+ voice costs about 3× a stock drum voice (stock render reused). The resource monitor
    (clock mode, T1) shows `drum+ x stock y` (% of the audio time) while drums play.

### Changed
- Boot screen version: `op1r 30`.

### Known
- Reopening the type browser on a drum+ slot highlights DRUM (not DRUM+).

## 2026-10-13 22:08 — op1r 29

Output `e660df64cb42140dfc032b9a05c504ac4d8214a5e8b5e7f436ff6e1dc694814c`

### Added
- **Sample editor: loop points.** The sampler's loop points are shown in the editor; a blue press switches blue /
  green from start / end to the loop points (drawn in blue / green while edited). They stay inside start..end and
  move along with trims, cuts and pastes.

### Fixed
- **Crackle with the quad LFO and heavy FX** (e.g. reverb plus a big delay): the quad LFO redid all its decoding
  for every voice on every audio block. It now decodes only when an encoder changes a value and advances its
  shared LFOs once per block. LFO-to-LFO modulation of a shared LFO can react one block (about 3 ms) later.
  Patch and hardware test by a user, thank you.

### Changed
- Boot screen version: `op1r 29`.

## 2026-10-13 21:16 — op1r 28 (web patcher fix)

Output unchanged (`b9a7739ffa9a1530e1032902e934d0905cdf6697480d4b6e726244819fd36a1b`).

### Fixed
- **Web patcher**: failed with `No known package with name 'sqlite3'` (built into Pyodide 314, no separate
  package anymore).

## 2026-10-13 20:30 — op1r 28

Output `b9a7739ffa9a1530e1032902e934d0905cdf6697480d4b6e726244819fd36a1b`

### Added
- **Sample editor**: red = volume (gain −60..+24 dB, saturating), Shift + red = scroll, or with transient mode on
  the transient sensitivity 1–7 (shown as `tr N`). Exponential fade curve (T3 cycles linear / power / exp).
  Sampler loop points are shown (display only).
- **Drum auto-cut**: equal mode — blue sets the number of slices (1–24, default 24); hits mode shows the
  sensitivity on the T2 label.

### Changed
- **Faster tape erase**: only the parts of the tape file that hold clips are cleared, not the whole 124 MB file.
- Boot screen version: `op1r 28`.

## 2026-10-13 16:02 — op1r 27

Output `bc3249bc56fd64ddb1a635e551a85595250781bee6b7eef563e2732e5645c07f`

### Fixed
- **Saves failing with "out of memory"** (dots, euclid, and the stock sequencer saves with many user presets): the
  firmware's database cache grew until its fixed memory was full, and from then on every save failed (with dots:
  the crash reported for op1r 18–25). The cache is now capped when the databases open. Analysis and fix by a user,
  thank you.
- Correction to op1r 26: its crash explanation (stack overwritten) was wrong; the crash came from the firmware's
  error report walking our code's stack frames. op1r 26's change still prevents it.

### Changed
- The firmware code block is smaller and ends below 0x01E40000 (its zeroed variables moved to a separate area), so
  it can coexist with other projects' modules loaded there.
- Boot screen version: `op1r 27`.

### Added
- **Source code published:** [op1r-src](https://github.com/pcppcp/op1r-src) (GPL-3.0-or-later), including
  the synth SDK and a guide for writing your own synth / effect plugins.
- **Choose your synths and FX**: `patch_op1.py --without clouds,granular` (or unticking them in the web patcher)
  hides custom synths / FX from the OP-1's selection lists. Their code stays in, so presets that use them still
  work. `--info` lists the names.

## 2026-10-13 14:31 — op1r 26

Output `60475eac4079ac1b07ea174ad87c8aeabed0bd3e72c56229df053d9a2a60ea4c`

### Fixed
- **Crash when the dots sequencer saves** (reported: Shift + white on dots, exception screen, op1r 18–25): when the
  database rejected the save, the firmware's error report copied the whole ~7 KB statement into a small stack buffer
  and crashed. Long saves (dots, euclid, tape markers) now go to sqlite directly and an error is just returned.
  If a save fails, the resource monitor (clock + T1) shows `db err N` (please include N in a report).

### Changed
- Boot screen version: `op1r 26`.

## 2026-10-13 14:09 — op1r 25

Output `12922293a255cb6952605149d24b7fd8d09b19ecc2177984b02d79405e45c79e`

### Added
- **Drum sample editor** (drum + scissors on the drum page): edits the last played pad's region (exact to the
  sample), zooms to it when a key is pressed; `fit` (trim the pad's silence), zero / normalize / reverse / DC / fade,
  copy, cut (zeroes), paste (overwrites).
- **Auto-cut** of a drum sample into pads (Shift + T3): the first 24 hits or 24 equal slices, preview, sensitivity on
  blue, undo with Shift + left.
- **Play position** line in the sample editors.

### Changed
- Transient detection stricter (fewer hits inside one sound).
- Boot screen version: `op1r 25`.

## 2026-10-13 13:19 — op1r 24

Output `9f73dec61fae7fb0c156ad7f0dbf2a10284fedc1e291e60544b6c5f6d5c6470f`

### Added
- **Sample editor** for the synth sampler (synth + scissors on the sampler page): start / end markers, zoom,
  scroll, zero-crossing and transient snap, trim (with undo and de-click fades), zero, normalize, reverse, DC offset,
  fades (in / out / both, linear / equal power), attenuation of the whole sample, copy / cut / paste of the
  selection through the stock clipboard (to the tape, a sampler slot or back into the editor). Key labels above
  T1–T4 in the stock font, Shift shows the alternate ones.

### Changed
- **Kali reverb**: green and red swapped: green = tone, red = mix; tone dial green, mix scale and title red.
  Reverbs saved before this version load with mix and tone exchanged.
- Boot screen version: `op1r 24`.

## 2026-10-13 07:03 — op1r 23

Output `d98805a53404ac7fe77ed23117028db133ac78a76ad50fddbc850cfd9d81ccae`

### Added
- **Punch in / out at markers**: tape held + REC arms punch mode (red markers, `[o]` around the record circle). The
  next marker in the travel direction (forward or reverse, also across the loop wrap) punches in, the next one
  punches out, then punch mode turns off. PLAY while punched in: 1st press ends punch mode (still recording), 2nd
  press stops recording; STOP stops; STOP while armed and stopped disarms; tape + REC again cancels.
- **License**: GPL-3.0-or-later with an additional permission to combine with the OP-1 firmware (LICENSE, NOTICE).

### Changed
- Boot screen version: `op1r 23`.

## 2026-10-12 23:34 — op1r 22

Output `5b20c4e874597b68f9b4d67ecceab8546e4746b468173bb621909aeb1a0db559`

### Added
- **Count-in before recording**: REC held + metronome (tape stopped) counts 4 / 8 / 16 beats with the stock
  metronome click, then starts recording on the next beat, hands-free until STOP. STOP or REC + metronome again
  cancels. Uses a fixed audible level if the metronome level is 0. Requested by users.
- **Settings page** on the clock / card screen, **T3**: COUNT-IN 4 / 8 / 16 (blue), saved.

### Changed
- **Metronome accent**: beat 1 of each 4/4 bar is an octave higher, also for the normal metronome. Bars follow the
  tape position (from the tape start, or from where a count-in recording started).
- Boot screen version: `op1r 22`.

## 2026-10-12 22:35 — op1r 21

Output `359e5d022882a5673efca2c957f32241bc9b997b2a573f58caeaba835e2bbf66`

### Added
- **Oblique Strategies cards** on Shift + help: a random card (never the same twice in a row) in the clock's place;
  Shift + help toggles card / clock, the last view is remembered; T1 / T2 still open the monitor / USB out page.
  Text in the OP-1 font; `' ( ) [ ]`, which the font lacks, are drawn separately. Idea and cards from
  ultralazr/op1-oblique-strategies (MIT; card texts by Brian Eno and Peter Schmidt).

### Changed
- Shift + help in clock mode switches between card and clock (stock: did nothing).
- Boot screen version: `op1r 21`.

## 2026-10-12 21:55 — op1r 20

Output `a5a719e8e8de936f9191628c2f9765c5b3a7f54772044e3778dfb8f780345be3`

### Added
- **Tape markers**: tape screen, red press sets a marker at the cursor, Shift + red press removes the one under the
  cursor, Shift + red turn jumps to the next / previous marker (wraps, also while playing). Up to 32, green ticks
  above the tracks that scroll and zoom with the tape, saved. Plain red still sets the record level.

### Changed
- Shift + red on the tape screen no longer changes the record level (it jumps between markers).
- Boot screen version: `op1r 20`.

## 2026-10-12 20:59 — op1r 19

Output `dbbf0a66c16903681dc2851b5444a69bd22a65bf92842baa9449cf6459a754e1`

### Added
- **USB track outs**: USB audio to the computer has 6 channels: main L/R (1–2) and tape tracks 1–4 (3–6),
  pre-fader, following tape speed and reverse, gap-free across the loop point.
- **USB out page**: clock screen (Shift + help), then **T2**; blue switches MASTER / MASTER + TRACKS at once, saved.
  MASTER (default) silences the track channels and saves 5–7 % CPU.

### Changed
- USB audio input is now 6 channels instead of 2 (a DAW sees main L/R on inputs 1–2 as before). Disk mode and MIDI
  are unchanged.
- Boot screen version: `op1r 19`.

## 2026-10-12 15:32 — op1r 18

Output `ca667abb81f458f6039d9959383a0ecce56f34f8fb6e811392f0c787affb894a`

### Added
- dots: **FX parameter locks.** Each trigger can set the instrument FX knobs 1–4 (FX1–FX4 in the white parameter
  list, `--` = off by default, 0–100 %); the knob returns to its own setting after the step's gate (TIE: at the slot's
  next trigger). Requested by a user.
- dots: **lock triggers** without a note: press blue while recording on an empty step (hollow square), again to
  remove it; a note key on it adds a note and keeps the locks.

### Fixed
- A synth patch whose type is unknown (a custom engine no longer in the firmware) locked the OP-1 with
  "patch.cpp:390 Invalid synth patch … error 1"; it now loads as the stock iter synth.

### Changed
- Boot screen version: `op1r 18`.

## 2026-10-12 14:17 — op1r 17

Output `118e6fe845d4d66cb400d7d65da76438a739d4a2031f8efc3ddb48a7423a6be1`

### Added
- **Resource monitor**: clock screen (Shift + help), then **T1**: CPU (total, from the idle time), audio (time spent
  in audio processing, with a peak marker), RAM (both heaps), disk (used / total) and the MIDI in / out buffer fill
  (peak, %). T1 again returns to the clock.

### Changed
- quad LFO: an LFO can no longer target itself (white skips its own F / A / O). With one target per LFO a self
  target had no audible effect; such stored targets are ignored.
- Boot screen version: `op1r 17`.

## 2026-10-12 11:23 — op1r 16

Output `7d49979e0e01927281898b9a0fcc49d09633650cb427b1bf15961113a77e67df`

### Added
- quad LFO: **LFOs as targets.** White now also reaches LFO 1–4's frequency (F, ±2 octaves), amount (A, ×0…2) and
  phase offset (O, ±½ cycle); an LFO can modulate itself. Several LFOs on one target add up.

### Changed
- quad LFO: new saved format. **Quad LFOs saved with op1r 15 or earlier load silent** (all four LFOs at defaults,
  amount 0) and have to be set up again; the first edit converts them.
- Boot screen version: `op1r 16`.

## 2026-10-12 10:40 — op1r 15

Output `b356970c524a00997b99529f56c4fd2c98370b554c2947dc3a2ba3fee9e2e81a`

### Fixed
- **MIDI sync to an external sequencer** (user report). With tempo sync = MIDI in, the OP-1's sequencers ignored MIDI
  START: a running pattern kept its own position, so the OP-1 played up to 3 clocks (≈ 60 ms at 120 bpm) early or
  late, different on every start. Now MIDI START restarts the stock pattern sequencer, dots and euclid so their first
  step falls on the master's first clock, also after a pause (when the OP-1 had fallen back to its internal tempo).
  Measured at 60 / 120 / 200 bpm: every note 1.0 ± 0.4 ms after the master's grid. Other stock sequencers (endless,
  arpeggio, finger, sketch, tombola) are unchanged.
- dots / euclid: steps fired one tick early (1/96 beat with the internal tempo, almost a clock with an external clock).

### Changed
- Boot screen version: `op1r 15`.

## 2026-10-11 22:45 — op1r 14

Output `297cac31ab66780fcb5f9e30c3772247b5cdba100d1b7da8b6d8831845eeb1a1`

### Added
- reverb: **own screen** with the Kali artwork instead of the generic FX screen. Blue (time) shows 1–6 arms,
  green (mix) lights the mix scale from the bottom, white (diffusion) brightens the skull necklace, red (tone) fades
  in the fire ring and flames; the TIME / DIFFUSION / TONE needles follow their knobs.

### Changed
- Boot screen version: `op1r 14`.

## 2026-10-11 22:01 — op1r 13

Output `a0b657bc2a8df53c3ee1513538f23774ed83e59809a65ee987e639b660525dbc`

### Added
- quad LFO: **LFO types** on red: VOIC (per voice), FREE, GATE (restarts at note-on), MONO (restarts at every note-on,
  shared), SHOT (one cycle, then holds), RAND (random value per note). Requested by a user (gate mode).
- quad LFO: **phase offset** (Shift + blue, 45° steps).

### Changed
- quad LFO: new screen, one row per LFO with output, frequency, amount, target (symbol + knob colour dot, drum icon
  on the drum page) and type. White now selects the target directly (12 targets, wraps); red selects the type.
- quad LFO: frequency and amount have 64 steps each (as the encoder steps before); patches with older quad LFOs load
  unchanged and switch to the new format when edited.
- Boot screen version: `op1r 13`.

## 2026-10-11 17:35 — op1r 12

Output `d294dcb3f419848cec66b57bc7f587ea86fd40e03ddd4fe726492804d6a28f2c`

### Added
- dots: **trigger parameters**, edited with white while recording (press white to switch between value and
  parameter): gate 5–100 % or tie, ratchet 1–8, chance 0–100 %, condition (ALL, 1:2 … 4:4), nudge ±12/96 beat,
  ratchet level ramp (off / up / down). New triggers start with defaults; recording over a trigger only changes
  its note.
- dots: **live recording**. The OP-1 REC key switches recording on / off on the dots screen (it no longer arms the
  tape there); pressing red switches the type between REC (step record) and LIVE. LIVE records keys at the playhead
  of the running slot, hard quantised, with the gate from the key hold time (longer than a step = tie); while the
  slot is stopped it records at the cursor.

### Changed
- dots: record mode is no longer toggled by pressing red (REC key instead); `REC` / `LIVE` moved to the top right.
- dots: saved data now includes the trigger parameters; patterns saved with op1r 11 still load.
- Boot screen version: `op1r 12`.

## 2026-10-11 15:29 — op1r 11

Output `b43716c5df59c5eeedfa4b6687bbd2a05945f46fc89955bec91e2bd65ca716f3`

### Added
- **dots** step sequencer (first iteration): 6 slots playing together, up to 64 steps each, shown as rows of
  16 dots. Blue cursor, Shift + white slot, red start/stop, Shift + red / Shift + C# start/stop all. Record mode
  (press red): keys add triggers at the cursor step by step, red = trigger level, Shift + blue erases, green length
  ±1, Shift + green extends to the next full row copying the row above. Mutes, 4 patterns, copy / paste / cut and
  saving as in euclid. Step rate (1/16) and gate are fixed for now.

### Changed
- Boot screen version: `op1r 11`.

## 2026-10-11 11:28 — op1r 10

Output `a3b0b6478dac3398a8fc0bb370aaf41f86e519116c869e63da7e2bd010984758`

### Added
- **MIDI CC control** (USB MIDI, OP-1 MIDI channel):
  - all front-panel keys except the keyboard: CC = key code + 5 (the OP-1 CTRL mode numbering), value ≥ 64 = press,
    < 64 = release, so combinations like REC + PLAY or Shift + key work. Transport: CC 38 REC, 39 PLAY, 40 STOP
  - the four encoders as relative CCs 102–105 (1–63 up, 65–127 down)
  - mixer: CC 106–109 track volume, 110–113 track pan (64 = centre), 114–117 track mute; CC 118 tape input level
  - CC 1–4 still go to the MIDI LFO; encoder presses are not mapped (CC 64 is the sustain pedal)

### Changed
- Boot screen version: `op1r 10`.
- `build_patch.py` refuses local builds (build time on the boot screen); build with `make_firmware.py --opz --release`.

## 2026-10-11 09:20 — op1r 9

Output `6057c2258b75741a69611b6f52cc577279e48be3fcbd3af025ccdc46cc2b64cd`

### Fixed
- quad LFO settings, custom FX page-2 values (clouds pitch, dry/wet, reverb) and the granular sample gain are now
  written into the instrument's patch, so they are saved with it. (Picking another LFO / FX / engine type still
  loads that type's defaults, as on the stock OP-1.)

### Changed
- Boot screen version: `op1r 9`.

## 2026-10-11 08:35 — op1r 8

Output `794934277973cd8a8ad9a3b2ec3f51149a6e15284dfac34793536f487d4da90a`

### Added
- quad LFO: **Shift page** with a table of all four LFOs. Blue frequency (Hz) or tempo division, green smoothing
  (0–7), white waveform (sine, triangle, ramp up, ramp down, square, sample & hold), red tempo sync on/off
  (4/1, 2/1, 1/1, 1/2, 1/4, 1/4T, 1/8, 1/8T, 1/16, 1/16T, 1/32).
- Patches saved with earlier versions keep their LFO frequencies (sine, free, no smoothing).

### Changed
- Boot screen version: `op1r 8`.

## 2026-10-10 21:18 — op1r 7

Output `ce6405cfe24c8f9fea06df67a13477fb51f1e6d247a2405b807dd49bbf88174c`

### Added
- granular: the **input** key opens "keyboard to sample" on a granular slot like on the sampler; the recording goes
  into the slot's sample buffer and is saved. The slot stays granular with its knobs (no switch to the sampler).
- granular: **red press** toggles page 2 = sample gain (0–4×, default 1×), stored per slot; the red dial gets a ring
  and shows the gain.

### Changed
- Boot screen version: `op1r 7`.

## 2026-10-10 20:43 — op1r 6

Output `1acdf3f18d1d2ea5e169b6428530ffec0dd8348844e3e0e934f0ec2b81a95bc1`

### Added
- Euclid: **level per slot** (note velocity 1–127, default 100) on page 2 of the red encoder, stored per pattern and
  saved. Always shown as a red bar at the right border (dim above the level); a triangle marks red page 2.
- Euclid: **lift / drop / scissors** on the euclid screen copy / paste / cut the selected slot; with **Shift** the whole
  pattern. Running slots keep running.
- Custom synth engines (supersaw, fmbell, granular) follow note velocity (euclid level, MIDI in).

### Changed
- Boot screen version: `op1r 6`.

## 2026-10-10 18:44 — op1r 5

Output `d4daaea0b7af55f58be545008346f8f54a11abd652945721084b0a6876ab717d`

### Added
- Euclid patterns: 4 per synth/drum, recalled with **Shift + F G A B** (any screen, also the tape view). Each
  pattern stores note, steps, pulses, rotation, rate, gate, octave and mute of all 6 slots and is saved. Switching
  is immediate; playing slots stay in time. P1–P4 is shown at the bottom left of the euclid screen.

### Changed
- Euclid: which slots are playing is global across patterns. Shift + red / Shift + C# start all six slots; a slot
  without a note in the current pattern runs silently and plays when a pattern with a note there is recalled.
- Euclid screen: the red play/stop row is gone; a playing slot shows a red dot in the centre of the big ring
  (and of its small ring, also when it has no note).
- Euclid settings saved by earlier versions load into pattern 1.
- Boot screen version: `op1r 5`.

## 2026-10-10 17:34 — op1r 4

Output `6747a7d67133990d690ac40dd5544c2484812d71fde0f0b7c2a72b4f78fc5213`

### Added
- Euclid: **Shift + C#** starts all slots at once, or stops all if any is running (any screen).
- Euclid: holding **REC** (tape armed) while Shift + C# starts the slots also starts the tape, like REC + PLAY, so
  the recording begins with the first step.

### Changed
- Boot screen version: `op1r 4`.

## 2026-10-10 16:27 — op1r 3

Output `b07eadec568f457325381007fadf0b12c2d74f5873c7307bb04a20832a989c8a`

### Added
- **reverb** FX: port of the Mutable Instruments Elements reverb (MIT, © Emilie Gillet), on instruments and as
  master FX. Blue time (decay, up to near-infinite), green mix, white diffusion, red tone (damping, dark to
  bright). Generic FX screen.

### Changed
- Boot screen version: `op1r 3`.

## 2026-10-10 15:28 — op1r 2

Output `6dfdb643b2c8337304e2ff226e0c50f6b77aa20a56c5f815b3ffee6d1a5ea40e`

### Added
- Euclid quick mute: Shift + G A B C D E (the last six white keys) mutes/unmutes slots 1–6, Shift + D# mutes or
  unmutes all. A muted slot keeps running (playhead moves, green dots dimmed) but plays no notes. Works from any
  screen while the sequencer is on.
- Euclid settings are saved: note, steps, pulses, rotation, rate, gate, octave and mute of every slot, plus the
  selected slot, per synth/drum. Saved in the background like the stock sequencers; slots come back stopped.

### Changed
- Boot screen version: `op1r 2`.

## 2026-10-10 14:15 — op1r 1

Output `4e037a342db27244ad4db863ded47e023e893e210d1ed42634824a08cda5ac69`

### Added
- Version number on the boot screen: `op1r 1` under the TE logo (replaces `R. 00246`).
- Animated **lab screen for the stock iter synth** (graphic `iter-lab.svg` from op1repacker, MIT License,
  © 2016 op1hacks). The gauges follow the knobs. Bubble speed follows the blue knob and the falling dashes the red
  knob. Bubbles, the flame (brighter with the volume), voice dots and the last played note react to playing.
  The pipes are brighter than in the original graphic.
- Quad LFO on drums: the envelope target now modulates the drum envelope.

### Fixed
- Quad LFO on drums: engine knob targets had no effect. They were applied in the drum envelope pass instead of the
  per-voice pass.

## 2026-10-10 10:30

Output `a8bc18bc27fa35ae08c42f0eccf33a8d582c7c5fea218f0d02d5aeb158aeaccf`

### Added
- **euclid** sequencer: an extra entry in the sequencer list (finger and the other stock sequencers are unchanged),
  for synth and drums.
  - 6 slots per mode, each a euclidean rhythm on one note. Shift + white selects the slot; a note key pressed on the
    euclid screen assigns its note at the current octave (later octave changes keep the slot's pitch, also on drums).
  - Encoders: steps, pulses, rotation (clockwise), red start/stop; Shift + red starts/stops all slots with a note.
    Encoder presses switch blue/green/white to rate, gate and octave.
  - Locked to the OP-1 tempo clock, polyphonic, sends MIDI notes. The left/right buttons change the keyboard octave
    as usual. Settings are live only (not saved yet).

## 2026-10-10 08:10 — v1.0

Output `b720d371722f1c48850358dc5eebba13602155e142f5f2ea30480389d4caf557`

### Added
- Quad LFO modulates **drums**: on the drum page, the synth target moves the drum engine knobs and the fx target
  moves the drum FX knobs, just like on the synth. Synth and drum LFOs run independently.

### Changed
- Drum page: the white encoder skips the envelope targets (drums have no envelope to modulate). Voice-mode LFOs
  on drums advance every block, so they behave like free-running ones.

## 2026-10-10 07:45

Output `c19c52e44440ef5b6930fbfab4a1f718e1f3e76db7e591e89ddf19dc92254926`

### Added
- Custom FX (tape, clouds) work as **master FX** in the mixer. The effect processes the mono sum and is added to
  both channels, so the dry stereo image is kept. Master and instrument instances keep separate state, so the
  same FX can run on an instrument and on the master at the same time.

### Fixed
- Selecting the filter as master FX while an instrument used a custom FX showed the instrument's FX screen,
  and the master ran the plain filter instead of the custom FX.

### Changed
- README: feature list rewritten (how to use tape, clouds and quad LFO); this changelog added.

## 2026-10-09 20:46

Output `138b6aa6a2e5ef055825b0160f5d42dd9a298a92d49609ce3b949a9e0a3f47cc`

### Added
- **clouds** granular FX (port of Mutable Instruments Clouds) with its own screen. Encoder presses switch to a
  second page; the red press freezes.
- **quad** LFO: four LFOs in one slot (frequency, amount, target, destination), full-screen page. Press an
  encoder to select LFO 1–4.
  - Targets: synth knob, envelope A/D/S/R, FX knob.
  - Each LFO runs per **voice** or **free-running** (white dot).

### Fixed
- "patch.cpp:390 Invalid synth patch … error 27" when loading patches that use the quad LFO.
- Quad LFO with FX targets had no effect.
- Tape echo screen synced to the audio clock. Wow depth increased.

## 2026-10-09 12:56

Output `c7031a7b1ad801e2b32a1d9c805802000641f5691a93ce302323a7952234d2bf`

### Fixed
- Tape echo could store a knob value outside the allowed range, which locked up the OP-1 ("Instr fx param out
  of range") on every boot. Bad stored values are now repaired automatically.

## 2026-10-09 11:58 — initial release

- Custom synth engines with their own screens: supersaw (chainsaw), fmbell (bell), granular.
- Tape echo FX with its own screen.
- Hidden OP-Z controller mode in COM → CTRL (SysEx `F0 00 20 76 00 01 03 F7` on, `… 00 F7` off).
- Patcher: checksum-verified, deterministic repack, contains no Teenage Engineering firmware.
