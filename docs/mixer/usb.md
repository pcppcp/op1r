---
layout: manual
title: "USB audio"
section: mixer
order: 2
---

# USB audio and the USB OUT page

<img class="shot" src="../images/c/usbout.png" alt="USB OUT page">
<p class="cap">Clock page + T2: master plus the tape tracks after their faders, the MIDI sequencer off, OP-LAB off.</p>

The OP-1 shows up as a **6-channel USB audio input** (24 bit, 44.1 kHz): main L/R on channels 1 – 2, tape tracks 1 – 4
on channels 3 – 6 (following tape speed and reverse). Record the four tracks separately in a DAW in one pass.

Clock page (<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/help.png' | relative_url }}" alt="help" title="help">) + <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2">:

| Encoder | Setting |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> USB OUT | **MASTER** (track channels silent, saves 5 – 7 % CPU; default), **MASTER + TRACKS PRE** (tracks before their mixer fader) or **MASTER + TRACKS POST** (after volume, level and mute) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> MIDI SEQ | the [MIDI sequencer](../midi/sequencer.html) on / off |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> OP-LAB | ON: the MIDI-only USB layout of older firmware, for an OP-lab (no USB audio). Applied at the next USB start: the page shows RESTART until then |

All three are saved. Tested on Linux and macOS; on Windows, if the OP-1 still shows 2 channels, remove the old OP-1
device entry once.
