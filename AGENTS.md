# BushScript Agent Rules

- Read `llms.txt` before writing; it is the sole truth for syntax, built-in signatures, qualifiers, limits, and error codes. Never invent built-ins not listed in `llms.txt`.
- Line 1 MUST be `//@version=6`, followed by one `indicator(...)` or `strategy(...)`.
- Give every `input.*` a clear title and market-agnostic default.
- Never place real orders; `strategy(...)` simulates on chart bars only.
- Use `account.*` only when requested; state so in the script's first comment (app prompts for permission).
- Compute in bar stage; keep `view`/`pointer`/`pixel` minimal (runs on GPU per frame; no bar mutation).
- Stay within checker, runtime, drawing, and pixel limits in `llms.txt`.
- Start from the closest template in `examples/`.
- Never read `bars/btc-1d.json` into context; pass its path to `bush --bars` only.
- If `bush` CLI is available: run `bush check <file> --bars bars/btc-1d.json --ticks 10 [--png out.png] --json`; require `status == ok` and safe fuel/memory/render headroom.
- Otherwise audit every identifier, named arg, qualifier, type, and stage boundary against `llms.txt`.
