---
layout: manual
title: "Install and update"
section: start
order: 1
---

# Install and update

op1r is a **patch** for the original OP-1 firmware R246. It contains no Teenage Engineering code: you provide the
official update file `op1_246.op1`, the patcher adds op1r to it.

## With the web patcher (easiest)

1. Download the official R246 update (`op1_246.op1`) from Teenage Engineering.
2. Open the [web patcher](../../web/) and drop the file on it. It checks that it is the original R246 image.
3. Choose which synths and effects to include (all by default) and download the patched file.
4. Install it like any OP-1 update: switch the OP-1 off, hold <img class="key" src="{{ '/docs/images/keys/COM.png' | relative_url }}" alt="COM" title="COM"> while switching it on (update mode),
   connect it to the computer and copy the file onto the disk that appears. The OP-1 installs it and restarts.

The boot screen then shows `op1r <n>`.

## Updating later, without a firmware file

An OP-1 that already runs op1r can be updated over USB MIDI:

- **Plugins:** in the web patcher, **Connect OP-1** shows the installed synths and effects. Tick to install, untick
  to remove; the OP-1 asks before anything changes (<img class="key" src="{{ '/docs/images/keys/T1.png' | relative_url }}" alt="T1" title="T1"> restart and apply, <img class="key" src="{{ '/docs/images/keys/T2.png' | relative_url }}" alt="T2" title="T2"> cancel). See
  [Plugin files](plugins.html).
- **Firmware:** the web patcher (or `tools/op1push.py` from op1r-src) stages the changed files while the OP-1 runs;
  the OP-1 then asks to restart and apply them.

## With Python

```sh
git clone https://github.com/pcppcp/op1r.git && cd op1r
python3 patch_op1.py /path/to/op1_246.op1            # -> /path/to/op1_246-custom.op1
python3 patch_op1.py /path/to/op1_246.op1 --plugins supersaw,clouds   # only these synths / FX
python3 patch_op1.py --info                          # what the patch contains + checksums
```

The patcher checks the input against the original R246 image, checks every file it touches before and after
patching, repacks deterministically and verifies the result against the reference build's checksum.

## Going back

The bootloader is never modified: flash the original `op1_246.op1` to go back to stock (it also restores the stock
sounds). Don't install an op1r older than 54 over a newer one. Your sounds and tape stay; op1r's extra data (plugin
settings in sounds, sequencer patterns) is ignored by the stock firmware and comes back with op1r.
