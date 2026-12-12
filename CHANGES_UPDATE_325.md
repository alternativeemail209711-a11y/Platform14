# UPDATE 325 - YEAR GUESS brought over from platform 11

Only this one game was taken from platform 11 (CRAFT_DEPLOY_UPDATE_174). Nothing else from platform 11 was brought over, and no existing game was changed (LUDO LETTERS, IDIOM DECODER, RANK IT, THIS OR THAT and all others are exactly as in 324).

## The game (`/yearguess/`)
- A famous event from history appears (for example "The first Moon landing"). Every viewer types the year they think it happened (`1969`, `in 1969`, `about 1969`, `1969 AD` all work; other chat is ignored).
- Nobody has to be fast: the round runs until the timer ends (40 seconds by default), then the CLOSEST guesses win. This makes it a good game when chat arrives with a delay.
- A viewer may change their guess; the last one counts (switch off in Settings and the first guess is final).
- The 69 events of platform 11, unchanged. No event comes back until all of them have been asked.
- Difficulty: Easy = events from 1700 on, Medium = from 1400 on, Hard = every event. Or fix the earliest / latest year yourself in Settings.
- When the round ends the real year and the six closest guesses are shown ("1990 - exact!", "3 yrs off" ...).

## How it fits platform 13
- Built on platform 13's arcade engine (same way as IDIOM DECODER), so it has Live / Test / Offline modes, the floating guess window, appearance looks, Autopilot, HOME card (NEW tag), records, profile pictures, leaderboard windows and test viewers (bots guess near the real year).
- Scoring: closest guess 5 points (editable: "Points for the closest guess"), second closest 60 % of that (3), third closest 40 % (2), every other guess within 10 years 1 point (editable), plus 1 extra point for the exact year. Platform 11 gave 4 points to the closest guess; platform 13's usual 5 is used here.
- Registered in: games list, HOME (card + colour + NEW tag), Autopilot (game list + settings), engagement hub, customize list, records names, platform sync, theme ribbon.

## Files
New: `server/arcade/games/pack-year.js`, `server/arcade/games/year-data.js` (add a line `[year, "The event"]` to add more events).
Changed (one line / one block each): `games/index.js`, `autopilot-config.js`, `home-cards-store.js`, `engagement-hub.js`, `game-customize.js`, `home-views.js`, `platform-sync.js`, `records-ui.js`, `theme.js`, `home.js`, `index.html`.
No new dependencies, no new environment variables.
