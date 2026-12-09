---
layout: manual
title: "Scenes"
section: tape
order: 10
---

# Scenes

<img class="shot" src="../images/c/scenes.png" alt="scene popup">
<p class="cap">The scene popup on the OP-1: scene A's number (green), scene B's (white), the fader (blue), and a bar for
each value (volume, pan, aux send, EQ, master FX); green / white marks are the locks of A / B.</p>

**Octatrack-style scenes for the mixer, the master EQ and the master FX.** 16 scenes; two at a time, A and B, with a crossfader
between them. A scene holds only what you lock into it.

## Locking values (mixer)

In the mixer, hold <img class="key" src="{{ '/docs/images/keys/7.png' | relative_url }}" alt="M1" title="M1"> (scene A, key 7) or <img class="key" src="{{ '/docs/images/keys/8.png' | relative_url }}" alt="M2" title="M2"> (scene B, key 8). While you hold it, the page shows that scene's
values instead of the current ones, and turning a knob changes **only the scene**: the sound does not change.
- Mixer (<img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1">): turn = track volume, <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn = pan (in aux mode the aux send, unless that encoder is on pan).
- EQ (<img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2">): low / mid / high (blue / green / white).
- Master FX (<img class="key" src="{{ '/docs/images/keys/T3.png' | relative_url }}" alt="T3" title="T3">): the FX knobs (page 2 for a plugin FX).

Only values you turn are locked; everything else stays unlocked. Let go and the page shows the current mix again.

The master FX values are stored relative to the knob's range (1 – 255), so a scene works with any master FX: a lock
at 75 % puts whatever effect is on at 75 % of that knob.

M1 and M2 do this instead of the stock mixer tricks.

## Copy, paste, cut

Hold <img class="key" src="{{ '/docs/images/keys/7.png' | relative_url }}" alt="M1" title="M1"> or <img class="key" src="{{ '/docs/images/keys/8.png' | relative_url }}" alt="M2" title="M2"> (mixer or tape) and press <img class="key" src="{{ '/docs/images/keys/lift.png' | relative_url }}" alt="lift" title="lift"> to copy that scene, <img class="key" src="{{ '/docs/images/keys/drop.png' | relative_url }}" alt="drop" title="drop"> to paste the copy into it,
<img class="key" src="{{ '/docs/images/keys/scissors.png' | relative_url }}" alt="scissors" title="scissors"> to cut it (copy, then clear). A note in the middle of the screen confirms.

## The popup (tape)

On the tape screen, **hold M1 or M2** to jump to scene A or B (only its locked values); let go and the mix goes back.

On the tape screen press <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/7.png' | relative_url }}" alt="M1" title="M1"> to open the popup (again to close it; synth, drum, tape or mixer close it
too). Play and stop work as on the tape; plain lift, drop, scissors and S6 do nothing here.

| Encoder | Turn | <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + press |
|---|---|---|
| <img class="key knob" src="{{ '/docs/images/keys/knob-b.png' | relative_url }}" alt="blue encoder" title="blue encoder"> | the crossfader A … B (<img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + turn: fine steps) | |
| <img class="key knob" src="{{ '/docs/images/keys/knob-g.png' | relative_url }}" alt="green encoder" title="green encoder"> | scene A: 1 – 16 | clear scene A |
| <img class="key knob" src="{{ '/docs/images/keys/knob-w.png' | relative_url }}" alt="white encoder" title="white encoder"> | scene B: 1 – 16 | clear scene B |

- A value locked in both scenes moves from A's value to B's.
- A value locked in one scene moves between its value when the popup opened and that scene's lock.
- Values not locked in A or B are not touched.
- The fader acts like turning the knobs: when you close the popup the mix stays where you left it.
- MIDI: CC 119 on the params channel moves the fader (0 = A, 127 = B), with the popup open or not.

## Example: a breakdown

1. Mixer: hold <img class="key" src="{{ '/docs/images/keys/7.png' | relative_url }}" alt="M1" title="M1"> and leave everything as it is now… or turn the drum track's volume up a bit. That is scene A.
2. Hold <img class="key" src="{{ '/docs/images/keys/8.png' | relative_url }}" alt="M2" title="M2">, turn the drum track down, the pad track up, and its aux send up to a reverb on the master. Let go:
   the mix comes back, scene B holds the breakdown.
3. Tape: <img class="key" src="{{ '/docs/images/keys/Shift.png' | relative_url }}" alt="Shift" title="Shift"> + <img class="key" src="{{ '/docs/images/keys/7.png' | relative_url }}" alt="M1" title="M1">, play, and turn blue: the drums fade out while the pad swells into the reverb; turn back for
   the drop.
