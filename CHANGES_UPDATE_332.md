# UPDATE 332 - SPOT THE DIFFERENCE brought over from platform 11

Only this one game was taken from platform 11 (CRAFT_DEPLOY_UPDATE_174). Nothing else from platform 11 was brought over, and no existing game was changed (NORTH TO SOUTH, QUICK ESTIMATE, HOW FAR? and all others are exactly as in 331).

## The game (`/spotdifference/`)
- Two rows of emojis (row A and row B) look the same, but exactly one position is different. Every tile is numbered, left to right, row by row (4, 6 or 8 tiles per row depending on the row length). Viewers type the position number; other chat is ignored.
- The same emoji families as platform 11 (fruit, dogs, faces, cars, stars, flowers, circles, fish) and the same difficulty rule: Easy = 8 very different emojis per row, Medium = 12 look-alikes, Hard = 16 look-alikes.
- Settings: Difficulty, Emojis per row (0 = by difficulty, up to 20) and How alike the emojis are (By difficulty / Very different / Look-alikes).
- Two hints, as on platform 11: first "It is in the first / second half", then "It is in row N". The first one appears by itself near the end of the round (40 s of 45 s); the host can also send both with the hint button.
- When the round ends the different position lights up green in both rows.
- The first three viewers with the right number score (2 points by default, editable), as on platform 11.

## How it fits platform 13
Built on platform 13's arcade engine (same way as RANK IT and PEEKABOO), so it has Live / Test / Offline modes, the floating guess window, appearance looks, Autopilot, HOME card (NEW tag), records, profile pictures, leaderboard windows, the difficulty button on the toolbar and test viewers. The numbered tiles need their own small screen file, as PEEKABOO has; no existing screen was changed.

## Files
New: `server/arcade/games/pack-spotdiff.js`, `server/arcade/public/games/spotdifference.js`.
Changed (registration only, one line / one block each): `games/index.js`, `autopilot-config.js`, `home-cards-store.js`, `engagement-hub.js`, `game-customize.js`, `home-views.js`, `platform-sync.js`, `records-ui.js`, `theme.js`, `home.js`, `index.html`.
No new data file, no new dependencies, no new environment variables.

## Checked
- The whole platform was started: `[SPOTDIFFERENCE] Mounted at /spotdifference`, `Platform ready ... 52 steps ok, 0 failed`; the game page, its screen file and the HOME card load.
- Played through the live connection on Easy, Medium and Hard and with 20 look-alikes: the two rows differ in exactly one position, the answer is not sent to the screen, the right number is accepted, a wrong number and ordinary chat are not, both hints give the right half and row, and the round ends with the different position marked. The screen file was also run on its own and draws the numbered tiles and the green mark.
- Comparing the new `app.pack` with the 331 one: exactly the 11 files above changed and 2 files were added; nothing was removed.
- Not tried in a real browser here: how the tiles look on your phone / TikTok screen. Worth a quick look in Test mode.
