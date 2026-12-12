# UPDATE 331 - NORTH TO SOUTH brought over from platform 11

Only this one game was taken from platform 11 (CRAFT_DEPLOY_UPDATE_174). Nothing else from platform 11 was brought over, and no existing game was changed (QUICK ESTIMATE, HOW FAR?, RANK IT and all others are exactly as in 330).

## The game (`/northsouth/`)
- Four world cities appear with letters A-D (the 157 big cities of platform 13's city list - the same ones platform 11 used). The question is either "SORT FROM NORTH TO SOUTH" or "SORT FROM WEST TO EAST".
- Viewers type all the letters in order, for example `CADB` (spaces, commas and arrows do not matter; other chat is ignored and does not use up an answer).
- Easy / Medium / Hard set how close two neighbouring cities may be (14 / 6 / 2.5 degrees, as on platform 11). Settings: Sort (North<->South and West<->East / North->South only / West->East only) and Cities to sort (3-6, default 4).
- One hint (the first city of the right order) appears after 75 % of the round time (platform 11: 45 s of 60 s); the host can also send it by hand.
- When the round ends the right order is shown with each city's latitude or longitude (for example "Dallas (97 W)").
- The same four cities are not repeated for about 60 rounds.

## How it fits platform 13
Built on platform 13's arcade engine (same way as RANK IT), so it has Live / Test / Offline modes, the floating guess window, appearance looks, Autopilot, HOME card (NEW tag), records, profile pictures, leaderboard windows, the difficulty button on the toolbar and test viewers. Scoring: the first three viewers with the right order score (3 points by default, editable), as on platform 11.

## Files
New: `server/arcade/games/pack-northsouth.js`.
Changed (registration only, one line / one block each): `games/index.js`, `autopilot-config.js`, `home-cards-store.js`, `engagement-hub.js`, `game-customize.js`, `home-views.js`, `platform-sync.js`, `records-ui.js`, `theme.js`, `home.js`, `index.html`.
No new screen file, no new data file, no new dependencies, no new environment variables.

## Checked
- The whole platform was started: `[NORTHSOUTH] Mounted at /northsouth`, `Platform ready ... 52 steps ok, 0 failed`; the game page and the HOME card load.
- Played through the live connection: the shown order matched real latitudes / longitudes, the right order (also typed in lower case with spaces and commas) was accepted, a wrong order was not, ordinary chat and a single letter were ignored, and the North->South only / West->East only, 6 cities and Hard settings were each tried.
- Comparing the new `app.pack` with the 330 one: exactly the 11 files above changed and 1 file was added; nothing was removed.
