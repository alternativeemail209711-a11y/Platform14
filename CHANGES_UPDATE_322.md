# UPDATE 322 - EIGHT NEW GAMES (Glass Bridge, Sea Battle, Odd Tile, Number Bomb, Liar Detective, Word Ladder, Maze Escape, Connect Four)

All eight are new concepts (none exists in the platform) and are built for TikTok LIVE chat: everyone can play by typing short messages, rounds are readable on a phone screen, and every game works in Live, Test (bots) and Offline modes like the other arcade games.

| Game | Idea | How the chat plays |
|---|---|---|
| 🌉 GLASS BRIDGE | Survival (Squid Game style). Two panes per step, one breaks. The safe panes follow a HIDDEN REPEATING PATTERN: early steps are luck, revealed steps are clues. Hearts, crowd bars, survivors list. | LEFT / RIGHT (also L R, kiri kanan, arrows) |
| 🚢 SEA BATTLE | The whole chat plays ONE cooperative Battleship with a limited shot budget (6x6 to 10x10). Hits/misses/sunk ships, radar hint, per-shooter recap. | Type a square: C4, 4C, "fire C4" |
| 🔍 ODD TILE | Find the one different tile in a grid of look-alike emojis (3 tiers of similarity) or letters (b/d, 6/9...). Grid grows every few rounds, wrong square = short lock-out, auto hints (row, then side). | Type a square: C4 |
| 💣 NUMBER BOMB | Hot-potato risk game. Hidden bomb number, every safe guess shrinks the range and scores, whoever types the bomb explodes and loses points; the bravest viewer wins. Live danger bar. | Type a number inside the range |
| 🕵️ LIAR DETECTIVE | Generated Knights-and-Knaves logic. 3-5 suspects, a solver guarantees exactly ONE solution. Questions: who lies / who is honest / how many liars / is X a liar. English, Bahasa Melayu, Bahasa Indonesia. Only the first answer counts. | Letters (A C), a number, YES/NO |
| 🪜 WORD LADDER | The chat builds one word ladder together (COLD > CORD > CARD > WARD > WARM). Every step must get closer to the target (BFS distance on the platform dictionaries). English / Melayu / Indonesia, 3-6 letters. | Type the next word |
| 🧭 MAZE ESCAPE | Chat steers one runner through a generated maze by VOTING every few seconds (majority direction). Fog of war, traps, remembered map. | up / down / left / right (U D L R, atas bawah kiri kanan, arrows) |
| 🔴 CONNECT FOUR | Chat (red) vs a minimax bot (yellow, 3 strengths). Vote a column every turn, majority plays. | column 1-7 |

## Files
* NEW server/arcade/games/: glassbridge.js seabattle.js oddtile.js numberbomb.js liardetective.js wordladder.js mazeescape.js connectfour.js votecore.js (shared chat-vote parsing)
* NEW server/arcade/public/games/: one screen renderer per game
* server/arcade/public/arcade.css (new styles at the end), arcade-page.js (cache version), games/index.js (registered)
* Registered everywhere a game must appear: home cards (index.html + home-cards-store + home.js colours + NEW tags), Autopilot (autopilot-config), records, theme taglines, Customize, platform-sync, engagement alerts.

All settings (difficulty, timers, points, lives, vote length...) are in each game's Settings panel like every other arcade game; the host's lamp button gives a hint in each game.
