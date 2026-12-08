---
layout: manual
title: "ENTE"
section: effects
order: 5
---

# ENTE

<img class="shot" src="../images/p/ente.png" alt="ENTE screen">
<p class="cap">The rubber duck, squeezed by the gain reduction. (host render; on the OP-1 the text is in its own font)</p>

**A sidechain compressor: duck your synth under a kick on the tape, or pump on the tempo.**

Effect · by pcppcp · plugin file `ente.op1p`

## How it works

The detector listens to a source you choose; the gain applies to the FX's own input. Sources: **self** (a
plain compressor), **t1 – t4** (a tape track before its fader, so a muted "ghost kick" track still triggers), <img class="key" src="{{ '/docs/images/keys/tape.png' | relative_url }}" alt="tape" title="tape">,
**in** (input), **inst** (on the master: the live instrument), **beat 1/1 … 1/16t** (pumps on the tempo, no audio
needed).

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | threshold −48 … 0 dB | attack 0.1 … 50 ms |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | ratio 1:1 … ∞ (ducking) | makeup 0 … +24 dB |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | release 20 ms … 1 s | sidechain high-pass |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | source (one entry per click) | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.

## Tips

Kick on track 1, synth playing live: ENTE on the synth FX, source t1, ratio high. With the master FX source set to instrument (FX2 routing), ENTE on the master ducks only your live playing.
