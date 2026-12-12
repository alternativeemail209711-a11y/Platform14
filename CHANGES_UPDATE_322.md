# UPDATE 322 - RANK IT and THIS OR THAT brought over from platform 11

Only these two games were taken from platform 11 (CRAFT_DEPLOY_UPDATE_174). Nothing else from platform 11 was brought over, and no existing game of platform 13 was changed.

## What was added
- **RANK IT** (`/rankit/`) - 3 to 6 items labelled A, B, C... with a topic (country population or size, fastest animals, tall things, big cities, rivers). Viewers type the letters from the most to the least (or the least to the most - the title says which), e.g. `BDAC`; spaces and commas do not matter. Easy / Medium / Hard control how close the numbers are. A hint names the first item at 45 % of the round time (or when the host presses the hint button). At the end the correct order is shown with the real numbers.
- **THIS OR THAT** (`/thisorthat/`) - two things and a question (which is bigger / faster / taller...?). Viewers type `A` or `B` (or 1 / 2). Each viewer's first answer is final; chat that is not A / B does not use up the one answer. The round runs until the timer ends, then the right answer and the real numbers show.
- Same data as platform 11: 6 number sets (~136 items) in `server/arcade/games/hilo-data.js`.

## How they fit platform 13
- Both are built on platform 13's own arcade engine (`server/arcade/games/pack-rank.js`), so they get everything the other arcade games have: settings (timing, scoring, leaderboard windows, test viewers), Live / Test / Offline modes, the floating guess window, appearance looks, Autopilot, HOME card, records, profile pictures, the difficulty button on the top toolbar (RANK IT).
- Scoring follows platform 13's rules: RANK IT - first three right viewers score (editable); THIS OR THAT - first answer only, first right answer 5 points, every other right answer 1 point (both editable in Settings).
- Registered in: games list, HOME (cards + colours + NEW tag), Autopilot (game list + settings), engagement hub, customize list, records names, platform sync, theme ribbon.

## Files
New: `server/arcade/games/pack-rank.js`, `server/arcade/games/hilo-data.js`.
Changed (one line / one block each): `games/index.js`, `autopilot-config.js`, `home-cards-store.js`, `engagement-hub.js`, `game-customize.js`, `home-views.js`, `platform-sync.js`, `records-ui.js`, `theme.js`, `home.js`, `index.html`.
