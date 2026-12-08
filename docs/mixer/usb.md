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

Clock page (Shift + help) + **T2**:

| Encoder | Setting |
|---|---|
| <span class="k b">blue</span> USB OUT | **MASTER** (track channels silent, saves 5 – 7 % CPU; default), **MASTER + TRACKS PRE** (tracks before their mixer fader) or **MASTER + TRACKS POST** (after volume, level and mute) |
| <span class="k g">green</span> MIDI SEQ | the [MIDI sequencer](../midi/sequencer.html) on / off |
| <span class="k w">white</span> OP-LAB | ON: the MIDI-only USB layout of older firmware, for an OP-lab (no USB audio). Applied at the next USB start: the page shows RESTART until then |

All three are saved. Tested on Linux and macOS; on Windows, if the OP-1 still shows 2 channels, remove the old OP-1
device entry once.
