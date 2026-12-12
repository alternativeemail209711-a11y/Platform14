# UPDATE 330 - QUICK ESTIMATE brought over from platform 11

Only this one game was taken from platform 11 (CRAFT_DEPLOY_UPDATE_174). Nothing else from platform 11 was brought over, and no existing game was changed (HOW FAR?, PEEKABOO, WORD LADDER, ANIMAL GROUPS, YEAR GUESS and all others are exactly as in 329; ESTIMATE IT, which was already in platform 13, is a different game and is untouched).

## The game (`/quickestimate/`)
- A big sum appears with the line "ESTIMATE THIS - NO CALCULATOR!" (for example `427 × 32`, `35% of 558`, `1914 + 2971 + 2368`, `4,051 ÷ 71`). Every viewer types an estimate (`13700`, `13,700`, `13.7k`, `1.2m` all work; other chat is ignored).
- Nobody has to be fast: the round runs until the timer ends (45 seconds, as on platform 11), then the CLOSEST estimates win - closest is measured as the difference compared with the real answer.
- A viewer may change their estimate; the last one counts (switch off in Settings and the first one is final).
- The same sums as platform 11. Easy: two-digit x two-digit multiplications. Medium: three-digit x two-digit, a percentage of a number (12, 15, 18, 35, 45, 65, 85 %) or adding three numbers. Hard: three-digit x three-digit, a decimal percentage of a big number, or a division. Settings can switch multiplication / percentage / adding-dividing questions on or off.
- When the round ends the sum with its real answer and the five closest estimates are shown ("3,558 - exact!", "5% off" ...).

## How it fits platform 13
- Built on platform 13's arcade engine (same way as YEAR GUESS and HOW FAR?), so it has Live / Test / Offline modes, the floating guess window, appearance looks, Autopilot, HOME card (NEW tag), records, profile pictures, leaderboard windows, the difficulty button on the toolbar and test viewers (bots estimate near the real answer).
- Scoring: closest estimate 5 points (editable: "Points for the closest estimate"), second closest 60 % of that (3), third closest 40 % (2), every other estimate within 10 % of the real answer 1 point (editable), plus 1 extra point for the exact answer. Platform 11 gave 4 points to the closest; platform 13's usual 5 is used here.

## Files
New: `server/arcade/games/pack-quickestimate.js`.
Changed (registration only, one line / one block each): `games/index.js`, `autopilot-config.js`, `home-cards-store.js`, `engagement-hub.js`, `game-customize.js`, `home-views.js`, `platform-sync.js`, `records-ui.js`, `theme.js`, `home.js`, `index.html`.
No new screen file (the generic screen is used), no new data file, no new dependencies, no new environment variables.

## Checked
- The whole platform was started and Quick Estimate played through the live connection: all four kinds of sum appear, the answer is not sent to the screen, ordinary chat is ignored, estimates in several formats are accepted, a viewer who changes their estimate counts once, and when the round ends the closest viewers score 6 (exact: 5 + 1), 3 and 2 points; the real answer and the closest estimates are shown. Easy, Medium and Hard and the three on / off switches were each tried.
- The game page, HOME card and Autopilot entry load; the platform starts with one more game and no new error.
- Comparing the new `app.pack` with the 329 one: exactly the 11 files above changed and 1 file was added.
