# Asymmetric Chess vs Stockfish (v6)

Static site, no build step. `public/index.html` is the v6 game (browser-synthesized Web Audio move sounds with `USE_EXTERNAL_SOUNDS = false`, and Stockfish source links in the footer).
`public/stockfish-19-lite-single.js` and `public/stockfish-19-lite-single.wasm` are Stockfish 19.0.1 (lite, single thread) from the npm package
`stockfish@19.0.1`, served from the same `public/` directory so the engine loads without any CDN (the game tries this first).
Stockfish is GPL-3.0: the license text is in `public/Copying.txt`; source: https://github.com/nmrugg/stockfish.js
(and https://github.com/official-stockfish/Stockfish).

`public/` also contains `_headers` (security and cache headers) and `favicon.ico`.

Deploy: Cloudflare Workers Static Assets (Workers Builds from GitHub) configured by `wrangler.jsonc` (`assets.directory = "./public"`, no build command, deploy command `npx wrangler deploy`).
Do not change the engine rules: no stand-in bot, no "aware" mode, the chip says "Stockfish 19".
