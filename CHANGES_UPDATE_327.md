# UPDATE 327 - WORD LADDER brought over from platform 11

Only this one game was taken from platform 11 (CRAFT_DEPLOY_UPDATE_174). Nothing else from platform 11 was brought over, and no existing game was changed (ANIMAL GROUPS, YEAR GUESS, LUDO LETTERS, IDIOM DECODER, RANK IT, THIS OR THAT and all others are exactly as in 326).

## The game (`/wordladder/`)
- A start word and an end word appear (for example COLD ➜ WARM) under "CLIMB THE LADDER", with the length of the shortest ladder.
- Viewers type the WHOLE ladder in one message, e.g. `COLD CORD CARD WARD WARM` (spaces, commas and capitals do not matter; typing the start word is optional). Every step must change exactly ONE letter and be a real English word. Any valid ladder counts, not only the shortest one.
- Same puzzle source as platform 11: `ladderPuzzle()` + the same shortest-path search (up to 6 steps), 25 tries to match the wanted ladder length.
- Difficulty: Easy 2-3 steps, Medium 3-4, Hard 4-5 (or fix the shortest / longest ladder, Settings). 120 seconds a round, as on platform 11.
- Hints as on platform 11: first hint (the first step) after about a third of the time, a second hint (the first three words) 25 seconds later; the hint button on the toolbar gives them at once. All editable in Settings.
- When the round ends the shortest ladder is shown.
- Ordinary chat (a single word, or more than 12 words) is ignored; a real ladder attempt that is not valid shows the usual "wrong" answer.

## How it fits platform 13
- Built on platform 13's arcade engine and the generic screen (the same way as IDIOM DECODER, YEAR GUESS and ANIMAL GROUPS), so it has Live / Test / Offline modes, the floating guess window, appearance looks, Autopilot, HOME card (NEW tag), records, profile pictures, leaderboard windows, test viewers and the difficulty button on the toolbar.
- Scoring follows platform 13's arcade rules: the first three viewers with a valid ladder score (editable in Settings). Platform 11 used 4 points per winner.
- The Word Ladder RACE inside the Team Arena duel format was already in platform 13 and is untouched.

## Files
New: `server/arcade/games/pack-ladder.js`.
Changed (registration only, one line / one block each): `games/index.js`, `autopilot-config.js`, `home-cards-store.js`, `engagement-hub.js`, `game-customize.js`, `home-views.js`, `platform-sync.js`, `records-ui.js`, `theme.js`, `home.js`, `index.html`.
No new dependencies, no new environment variables.

## Checked
- The whole platform was started from the new `app.pack` and played through the live connection: the round runs, ordinary chat and a one-word message are ignored, a ladder with a made-up or misspelled word is wrong, a valid ladder (with or without the start word) wins, the first three get 5 / 4 / 3 points, both hints appear in order and a third press changes nothing, and the full ladder shows at the end.
- `/wordladder/` and the HOME card load; Autopilot lists the game; the platform starts with one more game and no new error.
- Comparing the new `app.pack` with the 326 one: exactly the 11 files above changed and 1 file was added.
