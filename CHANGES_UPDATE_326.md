# UPDATE 326 - ANIMAL GROUPS brought over from platform 11

Only this one game was taken from platform 11 (CRAFT_DEPLOY_UPDATE_174). Nothing else from platform 11 was brought over, and no existing game was changed (YEAR GUESS, LUDO LETTERS, IDIOM DECODER, RANK IT, THIS OR THAT and all others are exactly as in 325).

## The game (`/animalgroups/`)
- An animal appears (for example "RHINOCEROSES") under the line "A group of these animals is called a...". It comes with possible group names: Easy 3, Medium 4, Hard 5 (or fix the number, 2-6, in Settings).
- Viewers type the letter (A, B, C...), its number, or the group name itself. Each viewer's first answer is final. Other chat does not use it up.
- The 31 animals of platform 11, unchanged (a pride of lions, a murder of crows, a parliament of owls, a crash of rhinoceroses, a bloat of hippopotamuses ...). No animal comes back until all 31 have been asked.
- Settings: Difficulty, Answer options, Show live counts, End the round early, points, timing (22 seconds by default, as on platform 11).
- When the round ends the right option is marked and the line under it explains it ("A crash of rhinoceroses - 3 of 5 got it right").

## How it fits platform 13
- Built on platform 13's arcade engine, the same way as IDIOM DECODER (and it uses the same screen), so it has Live / Test / Offline modes, the floating guess window, appearance looks, Autopilot, HOME card (NEW tag), records, profile pictures, leaderboard windows and test viewers.
- Scoring follows platform 13: first right answer 5 points, every other right answer 1 point. Platform 11 gave 3 (1 + 2 bonus for the fastest) and 1. Both are editable in Settings.
- Points are given when the timer ends, and a right answer looks the same as a wrong one while the round runs.
- One small fairness fix: some animals have more than one real group name (a "colony" of penguins, a "school" of sharks, a "pod" of hippos ...). Those other real names are never offered as a wrong choice for that animal, so nobody who knows the animal is marked wrong. The list is `ALSO_REAL` in `animal-data.js`.

## Files
New: `server/arcade/games/pack-animal.js`, `server/arcade/games/animal-data.js` (add a line `animals|group` to add more animals).
Changed (registration only, one line / one block each): `games/index.js`, `autopilot-config.js`, `home-cards-store.js`, `engagement-hub.js`, `game-customize.js`, `home-views.js`, `platform-sync.js`, `records-ui.js`, `theme.js`, `home.js`, `index.html`.
No new screen file (the Idiom Decoder screen is reused), no new dependencies, no new environment variables.

## Checked
- 600 generated rounds on Easy / Medium / Hard: right number of choices, no repeated choice, the right answer is always accepted (as letter, number or name), no other-real-name ever offered.
- The whole platform was started and played through the live connection: the round runs, the right answer is not sent to the screen before the end, a viewer's second answer and ordinary chat are ignored, 5 points to the first right answer and 1 to the others, the result line is correct after the timer.
- The game page, HOME card and Autopilot entry all load. The platform starts with one more game and no new error.
