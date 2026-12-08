# Install and update

[op1r manual](index.md) · [Install and update](install.md) · [Synth engines](synths.md) · [Effects](effects.md) · [LFOs](lfos.md) · [Sequencers](sequencers.md) · [Drums and samplers](drums.md) · [Tape](tape.md) · [Mixer and audio](mixer.md) · [MIDI and sync](midi.md) · [Keyboard, clock pages and tools](system.md) · [Plugin files](plugins.md) · [Screens](screens.md)

op1r is a patch for the original OP-1 firmware **R246**: you provide `op1_246.op1`, the patcher adds op1r.

**Easiest:** the [web patcher](https://pcppcp.github.io/op1r/web/) patches in your browser and can also update a connected OP-1 over USB.

The repository contains no Teenage Engineering firmware. You provide the original update file, and the
patcher applies only the differences stored in `data/`. These are our code, our screen SVGs and small
byte edits.

## Usage

Requirements: Python 3.8 or newer, standard library only.

```sh
git clone https://github.com/pcppcp/op1r.git && cd op1r
python3 patch_op1.py /path/to/op1_246.op1            # -> /path/to/op1_246-custom.op1
python3 patch_op1.py /path/to/op1_246.op1 -o op1-custom.op1
python3 patch_op1.py --info                          # what the patch contains + checksums
python3 patch_op1.py /path/to/op1_246.op1 --plugins supersaw,clouds   # only these synths / FX (default: all)
python3 patch_op1.py /path/to/op1_246.op1 --plugins none              # firmware only
```

**Choosing synths and FX:** the custom synth engines and effects are plugin files (`plugins/<name>.op1p` on the
OP-1), loaded by the firmware at boot. `--plugins` (or the ticks in the web patcher) picks which ones are installed;
`--info` lists the names. Sounds that use a missing one play the stock iter / filter until it is back, then they find
it again by name. With a selection the checksum differs from the one below: the firmware is still verified against
the reference build, each plugin file against its own checksum.

**Managing them later:** an OP-1 that runs op1r 34 or newer needs no firmware file for this. The web patcher
(**Connect OP-1**, section 3) shows the installed synths / effects, installs ticked ones and removes unticked ones over
USB MIDI; the OP-1 asks before anything changes (T1 restart and apply, T2 cancel). From the command line:
`op1push.py --port … --list` / `--delete plugins/<name>.op1p` / `--files plugins/<name>.op1p` (op1r-src).
Only install plugin files from people you trust: a plugin is program code with full access to the OP-1.

The patcher:
1. Checks the input SHA-256 against the original R246 image and refuses anything else.
2. Unpacks it (CRC-32 → LZMA → tar).
3. Checks every file it touches, both before and after patching (SHA-256 per file).
4. Repacks deterministically: original tar order and metadata, op1repacker's LZMA settings.
5. Checks the result against the reference build's SHA-256.

If only the last step differs while the archive content matched, your Python has a different liblzma
version. The firmware content is still verified identical, and `--accept-recompressed` writes it anyway.

| | SHA-256 |
|---|---|
| input `op1_246.op1` (original R246) | `c5315218f825f143b415ca554516541898abee843d3a236df0b54c04e1fb13a9` |
| output (reference build, all plugins) | `00a7f245e94ade69627b91b6885519e54d25325a1f5c9f35e01775af4f1405be` (also `python3 patch_op1.py --info`) |

Install the result like any OP-1 update (bootloader update mode). The bootloader is not modified, so the
original `op1_246.op1` can be flashed back; restore the stock sounds with it, and don't go back to an op1r below 54
(details: Recovery in the op1r-src README). **Use at your own risk.**

Original firmware files (`*.op1`, `*.ldr`, unpacked trees) are git-ignored and must never be committed.

See the [changelog](../CHANGELOG.md) for what changed between versions.

---

Something wrong or missing? [Open an issue](https://github.com/pcppcp/op1r/issues).
