# UPDATE 329 - HOW FAR? brought over from platform 11

Only this one game was taken from platform 11 (CRAFT_DEPLOY_UPDATE_174). Nothing else from platform 11 was brought over, and no existing game was changed (PEEKABOO, WORD LADDER, ANIMAL GROUPS, YEAR GUESS and all others are exactly as in 328).

## The game (`/howfar/`)
- Two cities appear (for example "Osaka ➜ Adelaide", with their countries). Every viewer types the straight-line distance between them in kilometres (`7748`, `7,748`, `7748 km`, `7.7k` all work; other chat is ignored).
- Nobody has to be fast: the round runs until the timer ends (45 seconds, as on platform 11), then the CLOSEST guesses win - closest is measured as the difference compared with the real distance.
- A viewer may change their guess; the last one counts (switch off in Settings and the first guess is final).
- Cities: the 157 big cities (tier 1-2) of the city list, the same ones platform 11 used. Difficulty: Easy = long distances (3,500 - 15,000 km), Medium 1,200 - 9,000 km, Hard = shorter, harder to judge (250 - 3,500 km). Or pick Short / Medium / Long yourself in Settings.
- When the round ends the real distance and the five closest guesses are shown ("7,748 km - exact!", "5% off" ...).

## How it fits platform 13
- Built on platform 13's arcade engine (same way as YEAR GUESS), so it has Live / Test / Offline modes, the floating guess window, appearance looks, Autopilot, HOME card (NEW tag), records, profile pictures, leaderboard windows, the difficulty button on the toolbar and test viewers (bots guess near the real distance).
- Scoring: closest guess 5 points (editable: "Points for the closest guess"), second closest 60 % of that (3), third closest 40 % (2), every other guess within 10 % of the real distance 1 point (editable), plus 1 extra point for the exact distance. Platform 11 gave 4 points to the closest guess; platform 13's usual 5 is used here.
- One small fix: platform 11 read the "k" of "8500 km" as "thousand" (8,500,000). Here the unit "km" is removed first, so "8500 km" is 8500. "9.5k" still means 9,500.

## Files
New: `server/arcade/games/pack-howfar.js` (uses the existing city list `server/citydle/cities.js`, nothing copied).
Changed (registration only, one line / one block each): `games/index.js`, `autopilot-config.js`, `home-cards-store.js`, `engagement-hub.js`, `game-customize.js`, `home-views.js`, `platform-sync.js`, `records-ui.js`, `theme.js`, `home.js`, `index.html`.
No new screen file (the generic screen is used), no new dependencies, no new environment variables.

## Checked
- The whole platform was started and How Far played through the live connection: the two cities show, the real distance is not sent to the screen, ordinary chat is ignored, guesses in several formats are accepted, a viewer who changes their guess counts once, and when the round ends the closest viewers score 6 (exact: 5 + 1), 3 and 2 points, a guess 10 % off scores 1 point if it is not in the top three, and the real distance and the closest guesses are shown.
- The game page, HOME card and Autopilot entry load; the platform starts with one more game and no new error.
- Comparing the new `app.pack` with the 328 one: exactly the 11 files above changed and 1 file was added.
