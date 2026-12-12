# UPDATE 324 - IDIOM DECODER brought over from platform 11

Only this one game was taken from platform 11 (CRAFT_DEPLOY_UPDATE_174). Nothing else from platform 11 was brought over, and no existing game was changed.

## The game (`/idiomdecoder/`)
- A saying appears with its possible meanings: Easy 3, Medium 4, Hard 5 (or fix the number, 2-6, in Settings).
- Viewers type the letter (A, B, C...), its number, or the full meaning. Each viewer's first answer is final; other chat does not use it up.
- The 46 idioms of platform 11, unchanged.
- Settings: Difficulty, Answer options, Show live counts, End the round early, points, timing (28 seconds by default).

## How it fits platform 13
- Built on platform 13's arcade engine, so it has Live / Test / Offline modes, the floating guess window, appearance looks, Autopilot, HOME card (NEW tag), records and profile pictures.
- Scoring follows platform 13: first right answer 5 points, every other right answer 1 point (platform 11 gave 3 and 1). Both are editable in Settings.
- Points are given when the timer ends, and a right answer looks the same as a wrong one while the round runs.
- No idiom comes back until all 46 have been asked.
- Three pairs of very similar meanings are never offered as choices in the same question (for example "Reveal a secret" and "Reveal a secret by accident").

## Files
New: `server/arcade/games/pack-idiom.js`, `server/arcade/games/idiom-data.js`, `server/arcade/public/games/idiomdecoder.js`.
Changed (registration only): `games/index.js`, `autopilot-config.js`, `home-cards-store.js`, `engagement-hub.js`, `game-customize.js`, `home-views.js`, `platform-sync.js`, `records-ui.js`, `theme.js`, `home.js`, `index.html`.

## Also in this build: LUDO LETTERS restored (taken from platform build 322)
Only the game LUDO LETTERS (`/ludo/`) was taken from build 322 and added to this 324 build. Nothing else from 322 was copied, and no other game was changed.
- Classic Ludo where you only get the dice after you unscramble a word. Solo (2-4 colours) or Team 2 v 2, 2 or 4 goals to win, bots fill empty seats, switchable board rules, word challenge in English / Bahasa Melayu / Bahasa Indonesia / mix. Live / Test / Offline modes, Autopilot, HOME card (NEW tag), records, leaderboard.
- New files: `server/ludo/{ludo-core.js, ludo-words.js, ludo-server.js}` and `server/ludo/public/{index.html, game.js, style.css, ludo-platform.css}`.
- Registered (one line or one block each) in: `server.js`, `server/autopilot/autopilot-config.js`, `server/engagement/engagement-hub.js`, `server/shared/home-cards-store.js`, `public/index.html` (card + colour), `public/home.js`, `public/home-views.js`, `public/shared/{platform-sync,records-ui,theme}.js`, `public/shared/game-chrome.css`.
- New saved files at runtime: `data/ludo-*.json`. No new dependencies, no new environment variables.
