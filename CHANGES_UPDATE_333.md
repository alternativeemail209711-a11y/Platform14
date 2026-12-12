# UPDATE 333 - RANK IT: 20 seconds per round by default

- RANK IT's default round time is 20 seconds (was 60). The hint (the first item of the right order) now appears after 45 % of the round, about 9 seconds. The time can still be changed in Settings (15 - 600 seconds).
- Only one value in `server/arcade/games/pack-rank.js` changed. THIS OR THAT and every other game are untouched.
- If you already saved RANK IT settings (or saved them as default) on your server, those saved settings are kept and still win; use Settings -> Round seconds -> 20 (and "save as default"), or the factory reset, to switch an existing setup.
- Checked: the platform starts with 0 failed steps and RANK IT reports 20 seconds; `app.pack` differs from 332 only in `pack-rank.js`.
