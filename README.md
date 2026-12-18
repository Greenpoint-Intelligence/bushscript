# BushScript

Sandboxed chart scripting language for Greenpoint (`.bush`). LLM-authored; read `AGENTS.md` and `llms.txt`.

## Files
- `AGENTS.md` — hard rules for writing/verifying `.bush` scripts (`CLAUDE.md` imports it)
- `llms.txt` — complete language spec, limits, diagnostics, and built-in signatures
- `skills/bushscript/SKILL.md` — agent skill (`npx skills add Greenpoint-Intelligence/bushscript`)
- `bars/btc-1d.json` — 501 daily bars (CLI fixture only; do not read into context)
- `examples/` (10 verified templates):
- `examples/bollinger-bands.bush` (overlay,ta.bb,plot,fill)
- `examples/close-in-3d.bush` (pane,view,scene3d,orbit)
- `examples/close-path.bush` (overlay,view,path,canvas)
- `examples/daily-close.bush` (overlay,request.security,input.symbol)
- `examples/moving-average-cross.bush` (overlay,ta.ema,plotshape,alertcondition)
- `examples/pixel-glow.bush` (pane,pixel,canvas.pixels,px.mix)
- `examples/range-table.bush` (overlay,table,label,barstate.islast)
- `examples/rsi-bands.bush` (pane,ta.rsi,hline,fill,bgcolor)
- `examples/strategy-average-cross.bush` (strategy,entry,close)
- `examples/tap-to-mark.bush` (pane,pointer,state,view)

## CLI (if `bush` installed)
`bush check <file> [--bars bars/btc-1d.json [--ticks N] [--png out.png [--size WxH]]] [--json]`
`bush llms [--out <path>|-]`

License: MIT (`LICENSE`).
