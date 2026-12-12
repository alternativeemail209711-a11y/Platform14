# UPDATE 334 - LUDO LETTERS: full Test lab, Offline solo / team play, Live fixes

Only LUDO LETTERS changed (`server/ludo/*`). Every other game is untouched.

## TEST mode - a bot crowd that tests everything
Settings -> **Test lab** (Test mode only).
- **Auto-play with fake viewers**: a crowd plays whole games through the same chat path TikTok uses. They JOIN (bare, with a colour, JOIN A/B, in Malay), unscramble words (also inside a sentence, with typos, with another real anagram, silence), type ROLL, pick tokens by number or AUTO, leave, get replaced, go AFK, and an intruder / a viewer who isn't seated tries to answer (must be ignored). Speed 1x to 20x.
- **Rotates the game format each game** (solo / team, 2 / 4 goals, 2-4 seats, blockades, forced capture, bonuses, no safe squares, no exact finish, captures off, three languages ...) and **steers toward whatever has not been tested yet**. Your own settings are never overwritten: they are restored when you stop, and the rotated rules are never saved to disk.
- **Coverage board**: 58 aspects of the game (lobby, word challenge, dice, moves, board rules, bonuses, host controls, winning). Each one ticks when it really happens (by the crowd, bots or you). A 2-hour simulation at 20x reaches 58/58.
- **The lab checks as it plays**: intruders must be ignored, no phase may get stuck, winners must really have their goals, tokens must stay on the board. Problems are listed in red.
- **Set up a situation**: 13 one-click scenarios (capture, safe square, blockade, home column, goal, overshoot, bonus 6, three 6s, all-in-base + 6, first-turn exit, forced capture, win next move, partner moves) + **Force the next dice**.
- **Run self-check**: rules engine (board geometry, every rule on hand-built positions), the word challenge in every language, and 400 random whole games checked move by move.

## OFFLINE mode - solo or team on one screen (learned from MEMORY)
- 👥 **Players** dialog opens in Offline mode: **Solo** (2-4 players) or **Team 2v2** (Team A = RED + YELLOW, Team B = GREEN + BLUE), 2 or 4 goals, one name per colour, empty name = a bot plays that colour. Names are remembered.
- Tap the **letters** to answer (or type), tap **ROLL**, tap a **glowing token** (or its ring) to move. In team mode tap your partner's chip to answer for them.
- Players are never replaced by a bot for being slow in Offline. **Play again** keeps the same players. Offline setup does not touch your saved Live settings.

## LIVE mode - fixes
- **JOIN mid-game could not take over a freed bot seat** (for example two players on neighbouring colours, one leaves, a new viewer types JOIN: nothing happened). Fixed. A placeholder bot in the lobby can also be taken over now.
- **First-turn exit never worked**: the first throw was marked "done" before the legal moves were worked out. Fixed.
- A viewer typing any number of two identical tokens (for example 3 for a token in the base when "1" was listed) is now accepted.
- A player who leaves (or gets replaced) while choosing a token is played by the bot in seconds instead of after the full timeout.
- A 6 earns the bonus turn even when no token could move.
- Nobody answering for 4 rounds in a row sends Live back to the lobby instead of playing on forever.
- A viewer whose JOIN is refused no longer floods the ticker (one notice per 20 s).
- JOIN accepts the colour emoji 🔴 🟢 🟡 🔵.

## Known: "Partner moves" cannot trigger with 2 or 4 goals
With 2 or 4 team goals the team has already won before one player has all four tokens home, so the setting only matters for more than 4 goals. It is labelled that way now. The rule itself is tested (the "partner" scenario uses 8 goals).

## How it was checked
- `node tools/ludo-selftest.mjs` - 51 engine / word checks, 600 whole random games, every move validated.
- `node tools/ludo-flowtest.mjs` - the real Ludo server on a fake clock: the bugs above stay fixed, Test auto-play reaches 58/58 with 0 problems, Offline solo + team games are played to the end through the tap events, Live listens only to chat and never exposes the word.
- Browser run: Offline dialog, tapping letters / ROLL / tokens, Test lab panel with auto-play.
