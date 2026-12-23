# Chess Lab (PWA)

A mobile-friendly, installable chess analysis web app.

## Features
- Interactive legal chessboard with both colours manually controlled by the user.
- Undo, redo, reset, board flip, promotion, and move history.
- Stockfish 17.1 Lite single-threaded browser engine.
- Adjustable approximate engine rating (1000–3000) and search depth.
- Best-move recommendation with one arrow for each analysed colour.
- No forced moves: recommendations never prevent legal experimentation.

## Run locally
A PWA needs a web server (not `file://`). From this folder, run:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Install on Android
1. Deploy this folder to an HTTPS static host (GitHub Pages, Netlify, or Cloudflare Pages).
2. Open the HTTPS site in Chrome on Android.
3. Use the browser menu → **Install app** or **Add to Home screen**.

## Engine notes
The app loads Stockfish 17.1 Lite Single from unpkg and chess.js from jsDelivr. Internet access is required on first load and for engine assets. The service worker caches the app shell; engine files are currently CDN-hosted and may need internet access. A selected UCI Elo is an approximate engine-strength setting, not a promise of exact human rating.

The two-colour panel runs a separate analysis with each colour set to move in the same board arrangement. The non-moving side's recommendation is a hypothetical analysis, not a legal move in the current turn. The board itself always enforces legal alternating turns.

Human-style explanations are practical summaries of positional ideas, not a mechanism for hiding computer assistance.

## License
Stockfish is GPL-3.0. See https://stockfishchess.org/ and the stockfish npm package license. chess.js is MIT licensed.


## Human-style decision layer

Chess Lab now asks Stockfish for up to five candidate continuations for each side. A local decision layer selects a practical move from the candidate set according to the strength setting and selected playing personality. The app then generates a concise, move-specific explanation and compares the new recommendation with the previous plan after the board changes. This is a rule-based adaptive layer over a chess engine, not a general-purpose language model.

The engine is loaded in the browser from the Stockfish 17.1 Lite single-threaded WebAssembly build on unpkg. An internet connection is required for the first engine load.
