---
layout: manual
title: "mixtur"
section: synths
order: 17
---

# mixtur

<img class="shot" src="../images/p/mixtur.png" alt="mixtur screen">
<p class="cap">The undertone ladder: string n is 1/n long, the four chosen ones in colour. (host render; on the OP-1 the text is in its own font)</p>

**A subharmonic organ after Oskar Sala's Mixtur-Trautonium, the sound of Hitchcock's *The Birds*.**

Synth engine · by ultralazr · plugin file `mixtur.op1p`

## How it works

The key you play is the **top** note. Four sawtooth dividers sound its undertones f/n (n = 1 … 24), all
locked to one master phase so they never drift, and two resonant formant band-passes colour the mixture into vowels.
Where the overtone series gives a major chord, the undertone series gives a minor one: the defaults (1, 2, 3, 5)
play an F-minor undertone chord under C4. Undertones below about 25 Hz fade out, so low keys don't crackle.

## Controls

| Encoder | Turn | Press, then turn (page 2) |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | divider A: undertone n (off, 1 … 24) | formant 1: 180 Hz … 4.07 kHz |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | divider B | formant 2: 500 Hz … 5.66 kHz |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | divider C | resonance Q 0.7 … 22 |
| <img class="key knob" src="{{ '/docs/images/keys/knob-o.png' | relative_url }}" alt="red encoder" title="red encoder"> | divider D | – |

Press an encoder to switch that knob between its page-1 and page-2 value; page-2 values are saved with the sound.

## Tips

Duplicate numbers are muted (they would only add up). Try 1, 3, 5, 7 for a darker, stranger chord.
