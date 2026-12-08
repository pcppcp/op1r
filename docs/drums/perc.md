---
layout: manual
title: "perc"
section: drums
order: 5
---
# perc: the PO-32 drum kit

perc is the sound engine of the Teenage Engineering PO-32 tonic (Microtonic) on the OP-1, by Serhii Tonkoshkuryk
(tonkoshkurik); the patch model, parameter maps and the transfer reader follow libpo32 (MIT, Eric Lewis). It is two
plugin files: **perc**, a drum type (in drum mode press <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> and pick PERC, next to DRUM, DBOX and DRUM+), and
**percsyn**, a synth engine with one sound across the keyboard.

## The sound

Every sound is one PO-32 patch of 21 values: an oscillator (sine, triangle or sawtooth; pitch, attack, decay) with a
pitch bend (decay, sine or noise modulation; rate and amount), a noise generator (low-pass, band-pass or high-pass
filter with frequency and resonance, and an envelope that is exponential, linear or modulated, with attack and
decay), the mix between oscillator and noise, distortion, one EQ band, the level, and three velocity amounts
(oscillator, noise and bend). A sound has two sides, **a** and **b**; the morph (<img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4">, <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">) moves between them.
The sounds are synthesised, not played from a sample.

## The kit

A perc kit has 24 sounds, one per key. A new kit starts as 24 library presets (kick, snare, hats, toms, cymbals,
bells, shakers, percussion). The pages edit the sound itself: <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> tone, <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> noise, <img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4"> mix (<img class="key" src="{{ '/docs/images/keys/T3.png' | relative_url }}" alt="T3" title="T3"> is the stock
FX page). Turn a knob to change a value, <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn for the second layer, press an encoder to change a mode (wave,
modulation mode, filter type, envelope shape). On the <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> layer of <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1">, blue is **sound**: it browses the library
presets and the sounds of a transfer. <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + blue press brings the key's own preset back (factory), <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + red
press undoes the last place, factory or browse, and again steps forward.
Hold a key and press **Lift** to copy its sound, hold another key and press **Drop** to paste it there, also into
another perc kit (one undo); without a key held, Lift and Drop are the stock ones.

A kit is saved as a normal drum patch with an extra `op1r` entry, so it shows in the OP-1's preset browser and saves
like any kit. Its sample is not played: it only holds a transfer recording.

## PO-32 transfers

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
3. **The new sounds are offered.** The page says `4 NEW ► F#2-A2`: the new sounds are previewed on the keys from
   the selected one forward, so you can play them. Turn blue to choose the key they start on, press blue to **place**
   them, press red to **skip**. A place is one undo.
4. **The kit remembers the recording.** Loading the kit again does not offer the same sounds again. A placed sound is
   edited like any other.

In **percsyn** the decoded sounds become the po-32 types of the synth, in <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + blue after the 10 built-in sounds.

| perc drum | |
|---|---|
| ![perc <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1">](../images/perc_drum_t1.png) **<img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> tone**: the oscillator and its bend (a kick) | ![perc <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2">](../images/perc_drum_t2.png) **<img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> noise**: filter and noise envelope (a snare) |
| ![perc <img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4">](../images/perc_drum_t4.png) **<img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4"> mix**: mix, drive, EQ and EQ gain (<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift">: morph between side a and b, level) | ![perc <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1">](../images/perc_drum_t1_shift.png) <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1">: sound browser, velocity, bend velocity and bend rate |
| ![perc transfer](../images/perc_drum_transfer.png) **a transfer waiting**: 4 new sounds from F#2; blue turn the key, blue press place, red press skip | ![perc placed](../images/perc_drum_placed.png) **placed**: the first of them, on F#2 (text in the OP-1 font on the device) |
