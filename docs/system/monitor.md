---
layout: manual
title: "Resource monitor"
section: system
order: 3
---

# Resource monitor

<img class="shot" src="../images/c/sysmon.png" alt="resource monitor">

Clock page + <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1">: CPU load, audio processing load (both with a peak marker), RAM, disk and the MIDI in / out buffer
fill. The audio bar is split into instruments (green), envelopes (blue), custom FX (white) and the rest (grey). <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder">
steps through detail pages: audio split, synth / sampler / drum voices, plugins, disk, boot times. <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> again goes
back to the clock.

Useful when stacking heavy engines and effects: keep the audio peak below the top to avoid dropouts.
