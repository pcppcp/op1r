---
layout: manual
title: "vapora"
section: synths
order: 27
---

# vapora

<img class="shot" src="../images/p/vapora.png" alt="vapora screen">
<p class="cap">An ocean under seven suns; notes ripple the water. Shift shows the values. (host render; on the OP-1 the text is in its own font)</p>

**Six-voice PADsynth pads: two detuned playback heads per voice, 14 characters, 15 factory presets.**

Synth engine · by AiAAAA · plugin file `vapora.op1p`

## How it works

Each voice plays two independently phased heads through precomputed PADsynth spectra, so pads are wide and
alive without a chorus. The screen is the control surface: the scene draws what the knobs do. Hold <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> to toggle
the readout with names and values. The 15 factory presets are in op1r-src (`synth_sdk/plugins/vapora/presets`).

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | morph: sound blend and wave movement | character: 14 sound families |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | thickness: detune / fullness | interval of the second head |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | brightness | each press cycles the seven suns |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | motion: modulation depth | speed of the modulation |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
