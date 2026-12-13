# Asymmetric Chess vs Stockfish (v5)

Static site, no build step. `index.html` is the v5 game unchanged.
`stockfish-19-lite-single.js` and `.wasm` are Stockfish 19.0.1 (lite, single thread) from the npm package
`stockfish@19.0.1`, served from the same folder so the engine loads without any CDN (the game tries this first).
Stockfish is GPL-3.0: the license text is in `Copying.txt`; source: https://github.com/nmrugg/stockfish.js
(and https://github.com/official-stockfish/Stockfish).

Deploy: Cloudflare Pages, no build command, output directory `/` (the repo root).
Do not change the engine rules: no stand-in bot, no "aware" mode, the chip says "Stockfish 19".
