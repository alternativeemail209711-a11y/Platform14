# UPDATE 328 - PEEKABOO brought over from platform 11

Only this one game was taken from platform 11 (CRAFT_DEPLOY_UPDATE_174). Nothing else from platform 11 was brought over, and no existing game was changed (WORD LADDER, ANIMAL GROUPS, YEAR GUESS, LUDO LETTERS, IDIOM DECODER, RANK IT, THIS OR THAT and all others are exactly as in 327).

## The game (`/peekaboo/`)
- A picture (one emoji) is hidden behind a square grid of tiles (6 x 6 by default). A new tile opens every few seconds - the tiles are spread over about 85 % of the round time, so the last one opens before the timer ends. 2 tiles are open at the start.
- Viewers type what they see. The FIRST right viewer wins and the round ends at once; every tile then opens and the letter boxes fill in.
- Points: the fewer tiles are open, the more points - 5 with almost none open, 1 when every tile is open (both editable in Settings, as on platform 11).
- Same pictures as platform 11, unchanged: 229 emoji in 5 categories (animals 63, food and drink 53, vehicles and places 29, nature and weather 22, objects and sports 62), with alternative names (HEN for chicken, BUNNY for rabbit ...). No picture comes back until all of its category (or all 229) have been asked.
- Settings: Category (random or one), Tiles across (3-10), Tiles open at the start, Points when every tile is open, Show the letter boxes, round seconds (40 by default, as on platform 11) and the usual points / timing settings.

## How it fits platform 13
- Built on platform 13's arcade engine with its own screen (`public/games/peekaboo.js`, the tile grid from platform 11), so it has Live / Test / Offline modes, the floating guess window, appearance looks, Autopilot, HOME card (NEW tag), records, profile pictures, leaderboard windows and test viewers.
- There is no hint button (platform 11 had none either).

## Files
New: `server/arcade/games/pack-peekaboo.js`, `server/arcade/games/peekaboo-data.js`, `server/arcade/public/games/peekaboo.js`.
Changed (registration only, one line / one block each): `games/index.js`, `autopilot-config.js`, `home-cards-store.js`, `engagement-hub.js`, `game-customize.js`, `home-views.js`, `platform-sync.js`, `records-ui.js`, `theme.js`, `home.js`, `index.html`.
No new dependencies, no new environment variables.

## Checked
- The whole platform was started and Peekaboo played through the live connection: the picture and the covered tiles are sent, the answer is not sent to the screen (only the usual Test-mode helper line), tiles open over time, a wrong answer is wrong, an alternative name wins, the first right viewer ends the round with points by tiles open (4 points with 5 of 36 tiles open), and at the end every tile is open and the answer is shown.
- The game page, its screen file, the HOME card and the Autopilot entry load; the platform starts with one more game and no new error.
- Comparing the new `app.pack` with the 327 one: exactly the 11 files above changed and 3 files were added.
