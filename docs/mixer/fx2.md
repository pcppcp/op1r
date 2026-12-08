---
layout: manual
title: "FX2 routing and aux sends"
section: mixer
order: 1
---

# FX2 routing and aux sends

<img class="shot" src="../images/c/fx2_route.png" alt="FX2 routing">
<p class="cap">The FX2 page with the source on aux, output to the stereo master.</p>

**Shift + mixer, T2** (T1 is the stock overview):

| Encoder | Choice |
|---|---|
| <span class="k b">blue</span> source: what the master FX processes | **master** (stock), **instrument** (only the live synth / drum: the tape stays dry), **aux** (the tape tracks' sends) |
| <span class="k g">green</span> destination | **stereo master** (not recorded) or **mono tape** (recorded on the selected track; in aux mode that track's own send is muted) |

## Aux sends

<img class="shot" src="../images/c/mixer_aux.png" alt="mixer with aux sends">
<p class="cap">Mixer T1 with aux on (our parts only): pan knobs, a send knob under each (pointer in the track colour), the volume at half size.</p>

With the source on **aux**, the mixer's T1 page shows a send knob under each pan knob, drawn like the pan knob, and
the volume numbers at half size. The send's pointer points from −135° (0 %) to +135° (100 %) in the track's colour.
**Press an encoder** to switch that track between aux (default) and pan; **Shift + turn** sets the selected one.

<img class="shot" src="../images/c/mixer_aux_pan.png" alt="a pan knob selected">
<p class="cap">Green pressed: its pan knob is selected (brighter), Shift + green now sets the pan.</p>
 Sends follow the track's volume and
mute. It works with every master FX, stock or plugin, and costs no CPU while the source is master.

## Examples

- **Reverb only on the vocals:** source aux, a reverb as master FX, turn up track 2's send only.
- **Print an effect:** destination mono tape, select an empty track, record: the master FX output goes onto it.
- **Duck the live synth under the tape's kick:** source instrument, [ENTE](../effects/ente.html) as master FX with
  source t1.
