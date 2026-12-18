---
name: bushscript
description: Write, edit, debug, and validate BushScript (`.bush`) chart indicators, strategies, custom canvas layers, pixel programs, and 3D scenes for Greenpoint.
---

1. Read `AGENTS.md` and `llms.txt` (sole truth for built-ins, types, qualifiers, limits, diagnostics).
2. Pick closest template from `examples/` (index in `README.md`). Do NOT read `bars/btc-1d.json`.
3. Write valid `//@version=6` script; verify every built-in name, named param, qualifier, and stage rule against `llms.txt`.
4. If `bush` CLI is installed, run `bush check <file> --bars bars/btc-1d.json --ticks 10 [--png out.png] --json` and confirm `status == ok` with headroom (inspect PNG if rendered).
