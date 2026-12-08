---
layout: manual
title: "Plugin files"
section: start
order: 3
---

# Plugin files

Synth engines, effects, sequencers, drum and sampler types and tools are **plugin files** on the OP-1
(`plugins/<name>.op1p`), loaded at boot. You can install and remove them one by one without a firmware update.

## Install and remove

- **Web patcher:** connect the OP-1 (**Connect OP-1**, section 3). It lists the installed plugins; tick to install,
  untick to remove. The OP-1 asks before anything changes: <img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> restarts and applies, <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> cancels.
- **Command line** (op1r-src): `op1push.py --port … --list`, `--files plugins/<name>.op1p`, `--delete plugins/<name>.op1p`.

A plugin is program code with full access to the OP-1: only install plugin files from people you trust.

## What happens when one is missing

Sounds remember engines and effects by **name**. A sound whose engine is missing plays the stock iter (an effect:
the stock filter) until the plugin is installed again; then it finds it again with all its settings. Sequencer
patterns and drum+ / sampler+ / perc kits come back the same way.

## A plugin that crashes at boot

If a plugin file locks the OP-1 while it starts, it is skipped on the next boot, so the OP-1 always comes back.
Remove or update it with the web patcher.

## Writing your own

The synth SDK and its guide are in [op1r-src](https://github.com/pcppcp/op1r-src)
([PLUGINS.md](https://github.com/pcppcp/op1r-src/blob/main/synth_sdk/PLUGINS.md)). The host harness renders your
screen and audio on a computer before you build.
