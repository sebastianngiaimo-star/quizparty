# QuizParty: notes for Claude Code

A Jackbox-style party quiz. The TV shows the game (`/host`), players join from their phones by QR code (`/`), and there's a question editor at `/editor`. README.md has the full feature list, data sources and setup steps. Read it before making big changes.

## Stack and layout
- Node 18+, Express 5, Socket.IO 4. No build step and no frontend framework: plain JS/HTML/CSS in `public/`.
- `server.js`: HTTP routes, editor API, uploads, QR codes, socket wiring.
- `lib/game.js`: rooms and the game engine. The server is the single source of truth, and the TV and phones only render the state they're sent.
- `lib/match.js`: forgiving answer matching (accents, plurals, roman numerals, typos, kana/kanji, aliases).
- `public/host.*` is the TV, `public/player.*` the phones, `public/editor.*` the editor, `public/audio.js` the music and sound effects (synthesized in the browser), and `public/i18n.js` the UI strings.
- `data/quiz.json` holds all game content (about 2 MB). It is committed on purpose because the free host wipes files on restart.
- `tools/` contains the content pipeline (see below). `android-tv/` contains the full-screen TV wrapper app, which is built by the GitHub Action.

## Commands
- `npm install`, then `npm start` to run on port 3000.
- `npm test` plays every mode with 4 simulated phones (`test/simulate.js`). The server must already be running. Run it after any change to game logic.
- `npm run lists` rebuilds the HILO/SQUARES topics in `data/quiz.json` from `tools/lists/` (index.json, titles.json, alias files) and re-checks for ambiguous aliases.
- `node tools/build-trivia.js tools/trivia-src && node tools/add-lists.js` rebuilds `tools/lists/trivia.json` from the per-subtopic source files in `tools/trivia-src/` (one SLUG.json per subtopic, slugs mapped in MAP) and merges it into `data/quiz.json`. Add new slugs at the end of MAP so existing option orders stay the same.
- `npm run online` runs the game through a temporary Cloudflare tunnel, for playing with friends over Discord.
- To test with real phones on the home Wi-Fi, open `http://<PC LAN IP>:3000/host`, not localhost, and open the port with `sudo firewall-cmd --add-port=3000/tcp` (the PC runs Nobara Linux).

## Deployment
- Hosted on Render's free plan from this repo (`render.yaml`): https://quizparty-mtpv.onrender.com. The TV opens `/host`.
- Pushing to `main` redeploys. The free plan sleeps when idle, so wake it a few minutes before playing.
- Edits made in the online editor are lost on restart. Make content changes locally, commit `data/`, and push.
- Optional environment variables: `ADMIN_PASSWORD`, `PUBLIC_URL`, `DATA_DIR`.
- At the event there's no PC, only the smart TV, a tablet and phones, possibly on a phone hotspot.

## Decisions the owner has made (keep these)
- Everything is in English. Anime and game answers also accept Spanish and Japanese names.
- Stay as close as possible to Jackbox Survey Scramble in rules, flow, animations and sounds.
- HILO/SQUARES lists must use real ranked data with a cited source, never made-up survey numbers. Topic titles state their geography (e.g. "America's Favorite Beers").
- Trivia is mostly medium/hard, except Warcraft III and WoW: Forever, which are easy/medium. Every question has a source link. Anime and game questions are in-universe only (no creators, studios or esports). Peru questions only go back to 1980.
- Scores stay under 3 digits per game and reset every game.
- The TV defaults to lite mode because the smart TV's browser lagged. `?fx=1` turns on full effects for PC screens.
- A nickname shared by two answers deliberately matches nothing.
- Menu categories combine freely, with per-category subtopic checkboxes (none ticked means all).

## Open ideas
- Sports topics have only one list per subtopic (All-time legends, Football (soccer), Basketball, Wrestling (WWE)). More lists were offered but haven't been added yet.
