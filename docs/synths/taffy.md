---
layout: manual
title: "taffy"
section: synths
order: 26
---

# taffy

<img class="shot" src="../images/p/taffy.png" alt="taffy screen">
<p class="cap">A girl blowing a bubblegum bubble: its outline is the wave. (host render; on the OP-1 the text is in its own font)</p>

**Phase distortion in the style of Casio's CZ synths.**

Synth engine · by Hundekraft · plugin file `taffy.op1p`

## How it works

A cosine read through a bent phase: the further it is bent, the brighter the wave, with no filter. Each note
starts with extra bend that falls away (envelope), and red mixes in the CZ resonant wave.

## Controls

| Encoder | Turn |
|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | wave: saw → square → pulse → saw-pulse |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | distortion (DCW): pure cosine … bright |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | envelope: extra distortion at note start |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | resonance: the CZ resonant wave |
