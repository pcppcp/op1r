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
alive without a chorus. The screen is the control surface: the scene draws what the knobs do. Hold **Shift** to toggle
the readout with names and values. The 15 factory presets are in op1r-src (`synth_sdk/plugins/vapora/presets`).

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <span class="k b">blue</span> | morph: sound blend and wave movement | character: 14 sound families |
| <span class="k g">green</span> | thickness: detune / fullness | interval of the second head |
| <span class="k w">white</span> | brightness | each press cycles the seven suns |
| <span class="k r">red</span> | motion: modulation depth | speed of the modulation |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.
