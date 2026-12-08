---
layout: manual
title: "Synth engines"
section: synths
order: 0
index: true
---

# Synth engines

Every engine is a plugin file, chosen like a stock engine: press
<img class="key" src="{{ '/docs/images/keys/synth.png' | relative_url }}" alt="synth" title="synth">, then <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> and pick it from the list. The four encoders are the engine's knobs (<img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> page); the
envelope (<img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2">), FX (<img class="key" src="{{ '/docs/images/keys/T3.png' | relative_url }}" alt="T3" title="T3">) and LFO (<img class="key" src="{{ '/docs/images/keys/T4.png' | relative_url }}" alt="T4" title="T4">) work as on the stock engines. Many engines have a **page 2**: press an encoder and
it turns a second value (see [Basics](../start/basics.html)). Sounds remember the engine by name, so they play again
after the plugin was removed and installed again.

<div class="cards">
<a class="card" href="aether.html"><img src="../images/p/aether.png" alt=""><b>aether</b><span>A tilt theremin: the key sets the note, tilting the OP-1 plays it.</span></a>
<a class="card" href="amp.html"><div style="height:96px"></div><b>amp</b><span>An input instrument: plays the mic / line / radio / USB input through a guitar-amp model, with a tuner.</span></a>
<a class="card" href="arc.html"><img src="../images/p/arc.png" alt=""><b>arc</b><span>William Duddell's singing arc (1899): an arc lamp that oscillates, from a clean sine to a screaming buzz.</span></a>
<a class="card" href="bloodmoon.html"><img src="../images/p/bloodmoon.png" alt=""><b>bloodmoon</b><span>A gothic organ with a haunted bell strike.</span></a>
<a class="card" href="blot.html"><img src="../images/p/blot.png" alt=""><b>blot</b><span>TB-303 style acid bass: saw or square into the 303 ladder with a decaying filter envelope and accent.</span></a>
<a class="card" href="brassophone.html"><img src="../images/p/brassophone.png" alt=""><b>brassophone</b><span>Brass from a phase-warped sine whose timbre and pitch follow the envelope.</span></a>
<a class="card" href="cross.html"><img src="../images/p/cross.png" alt=""><b>cross</b><span>A monophonic bass voice in the spirit of a classic three-oscillator ladder synth, for French-touch lines.</span></a>
<a class="card" href="dddd.html"><img src="../images/p/dddd.png" alt=""><b>dddd</b><span>Harsh noise, paraphonic: one wall of noise that every held key adds to.</span></a>
<a class="card" href="elg.html"><img src="../images/p/elg.png" alt=""><b>elg</b><span>A drone synth: three slowly moving saws per voice, growl and a resonant filter.</span></a>
<a class="card" href="eva.html"><img src="../images/p/eva.png" alt=""><b>eva</b><span>A space choir: a warm 1980s film-score pad heard through an astronaut's helmet radio.</span></a>
<a class="card" href="fmbell.html"><img src="../images/p/fmbell.png" alt=""><b>fmbell</b><span>Two-operator FM for bells, electric pianos and metallic plucks.</span></a>
<a class="card" href="granular.html"><img src="../images/p/granular.png" alt=""><b>granular</b><span>Plays the slot's own sample as clouds of short grains: frozen textures, stretched vowels, shimmering pads.</span></a>
<a class="card" href="hollowsaint.html"><img src="../images/p/hollowsaint.png" alt=""><b>hollow saint</b><span>A haunted hurdy-gurdy: bowed strings, a drone, the wheel's buzz and a cathedral.</span></a>
<a class="card" href="iter-lab.html"><img src="../images/p/iterlab.png" alt=""><b>iter (lab screen)</b><span>The stock iter synth with an animated lab screen.</span></a>
<a class="card" href="juni.html"><img src="../images/p/juni.png" alt=""><b>juni</b><span>A six-voice polysynth in the manner of the early-80s one-DCO polys, chorus included.</span></a>
<a class="card" href="mbira.html"><img src="../images/p/mbira.png" alt=""><b>mbira</b><span>A thumb piano: steel tines plucked into a wooden box, with optional bottle-cap buzz.</span></a>
<a class="card" href="mixtur.html"><img src="../images/p/mixtur.png" alt=""><b>mixtur</b><span>A subharmonic organ after Oskar Sala's Mixtur-Trautonium, the sound of Hitchcock's *The Birds*.</span></a>
<a class="card" href="moai.html"><img src="../images/p/moai.png" alt=""><b>moai</b><span>A Minimoog-style voice: three oscillators, noise, a transistor ladder with contour, 121 sounds.</span></a>
<a class="card" href="monolit.html"><img src="../images/p/monolit.png" alt=""><b>monolit</b><span>A three-oscillator ladder synth for bass and lead, on macro knobs.</span></a>
<a class="card" href="percsyn.html"><img src="../images/p/percsyn.png" alt=""><b>percsyn</b><span>One PO-32 / Microtonic drum sound across the keyboard; part of [perc](../drums/perc.html).</span></a>
<a class="card" href="pew.html"><img src="../images/p/pew.png" alt=""><b>pew</b><span>A drawbar organ through a rotary speaker.</span></a>
<a class="card" href="reactor.html"><img src="../images/p/reactor.png" alt=""><b>reactor</b><span>Four sine "rods" in a feedback loop: push the heat and the core goes critical.</span></a>
<a class="card" href="reedie.html"><div style="height:96px"></div><b>reedie</b><span>A physical-model reed that goes from clarinet to oboe and on into pipes that were never built.</span></a>
<a class="card" href="sid.html"><img src="../images/p/sid.png" alt=""><b>sid</b><span>Six voices, each a three-oscillator mini-chip after the C64's SID.</span></a>
<a class="card" href="supersaw.html"><img src="../images/p/supersaw.png" alt=""><b>supersaw</b><span>A thick lead and pad voice: two detuned saws over a sub sine, driven into a soft clip.</span></a>
<a class="card" href="taffy.html"><img src="../images/p/taffy.png" alt=""><b>taffy</b><span>Phase distortion in the style of Casio's CZ synths.</span></a>
<a class="card" href="vapora.html"><img src="../images/p/vapora.png" alt=""><b>vapora</b><span>Six-voice PADsynth pads: two detuned playback heads per voice, 14 characters, 15 factory presets.</span></a>
<a class="card" href="wavetable.html"><img src="../images/p/wavetable.png" alt=""><b>wavetable</b><span>Two detuned wavetable oscillators into an analog-style ladder.</span></a>
<a class="card" href="windwood.html"><div style="height:96px"></div><b>windwood</b><span>A clarinet by physical modelling, fitted to recordings of a real one, playable over the whole keyboard.</span></a>
</div>
