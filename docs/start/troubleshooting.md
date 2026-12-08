---
layout: manual
title: "Troubleshooting"
section: start
order: 4
---

# Troubleshooting

## The crash screen

If the OP-1 crashes, its error screen shows the op1r version and the code addresses on the crashed stack (plugins
by name). Take a photo of it and attach it to a bug report: the addresses tell where it happened. The web patcher's
crash page (and `tools/op1crash.py` in op1r-src) decodes such a photo's numbers.

## A plugin locks the OP-1 at boot

It is skipped on the next boot automatically. Remove or update it with the web patcher.

## Back to stock

Flash the original `op1_246.op1` (update mode: hold <img class="key" src="{{ '/docs/images/keys/COM.png' | relative_url }}" alt="COM" title="COM"> while switching on). The bootloader is untouched, so this
always works. It also restores the stock sounds.

## Reporting

Open an issue on [GitHub](https://github.com/pcppcp/op1r/issues) with the op1r version (boot screen), what you did,
what you expected and what happened.
