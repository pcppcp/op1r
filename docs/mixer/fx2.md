---
layout: manual
title: "FX2 routing and aux sends"
section: mixer
order: 1
---

# FX2 routing and aux sends

<img class="shot" src="../images/c/fx2_route.png" alt="FX2 routing">
<p class="cap">The FX2 page with the source on aux, output to the stereo master.</p>

**<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/mixer.png' | relative_url }}" alt="mixer" title="mixer">, <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2">** (<img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> is the stock overview):

| Encoder | Choice |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> source: what the master FX processes | **master** (stock), **instrument** (only the live synth / drum: the tape stays dry), **aux** (the tape tracks' sends) |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> destination | **stereo master** (not recorded) or **mono tape** (recorded on the selected track; in aux mode that track's own send is muted) |

## Aux sends

<img class="shot" src="../images/c/mixer_aux.png" alt="mixer with aux sends">
<p class="cap">Mixer T1 with aux on (our parts only): pan knobs, a send knob under each (pointer in the track colour), the volume at half size.</p>

With the source on **aux**, the mixer's <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> page shows a send knob under each pan knob, drawn like the pan knob, and
the volume numbers at half size. The send's pointer points from −135° (0 %) to +135° (100 %) in the track's colour.
**Press an encoder** to switch that track between aux (default) and pan; **<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn** sets the selected one.

<img class="shot" src="../images/c/mixer_aux_pan.png" alt="a pan knob selected">
<p class="cap">Green pressed: its pan knob is selected (brighter), Shift + green now sets the pan.</p>
 Sends follow the track's volume and
mute. It works with every master FX, stock or plugin, and costs no CPU while the source is master.

## Examples

- **Reverb only on the vocals:** source aux, a reverb as master FX, turn up track 2's send only.
- **Print an effect:** destination mono tape, select an empty track, record: the master FX output goes onto it.
- **Duck the live synth under the tape's kick:** source instrument, [ENTE](../effects/ente.html) as master FX with
  source t1.
