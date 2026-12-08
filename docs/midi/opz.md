---
layout: manual
title: "OP-Z controller mode"
section: midi
order: 4
---

# OP-Z controller mode

A hidden mode in <img class="key" src="{{ '/docs/images/keys/COM.png' | relative_url }}" alt="COM" title="COM"> → CTRL that makes the OP-1 a controller for an OP-Z. Switch it on by sending the SysEx
`F0 00 20 76 00 01 03 F7` from the host (any MIDI tool that can send SysEx); `F0 00 20 76 00 01 00 F7` switches it off.
