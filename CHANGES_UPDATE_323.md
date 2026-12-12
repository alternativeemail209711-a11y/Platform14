# UPDATE 323 - RANK IT and THIS OR THAT: many more questions

Only RANK IT and THIS OR THAT changed (`server/arcade/games/hilo-data.js`, `server/arcade/games/pack-rank.js`). No other game was touched.

## What is new
- **48 topics, about 920 items** (was 6 topics, 136 items). Groups:
  - Geography: country population / size / crowding / economy, big cities, rivers, lakes, islands, seas and oceans, continents, countries per continent, mountains, deep places, rainiest places, languages
  - Malaysia: state size, state population, Malaysian mountains, distance from Kuala Lumpur
  - Animals & Nature: fastest, heaviest, lifespan, length, wingspan, trees, dinosaurs
  - Buildings & Things: tall things, long things, everyday weights
  - Space & Science: planet size, distance from the Sun, length of a day, length of a year, far away in space, fast things, dense materials
  - Food & Health: food calories, caffeine, hot chillies
  - Sport & Fun: sports balls, stadiums, movie earnings, movie length, video game sales
  - History & Tech: how old is it (landmarks), inventions, company age, social apps
- **THIS OR THAT asks both ways**: "Which is BIGGER?" and "Which is SMALLER?" (FEWER / SLOWER / SHORTER / LOWER ... for every topic), picked at random - 96 different questions in all, and the same two things can be asked both ways.
- **RANK IT** says what to sort by for each topic ("FROM THE MOST PEOPLE TO THE FEWEST PEOPLE", "FROM THE OLDEST TO THE NEWEST" ...), either direction at random. 81 different headings.
- **Settings -> Topic** now has: Every topic (mixed), 8 group choices (e.g. "Group: Malaysia"), and each of the 48 topics. Old saved choices (e.g. COUNTRY POPULATION) still work.
- **No quick repeats**: the same pair (THIS OR THAT) or the same set of items (RANK IT) does not come back for about 60 rounds.
- **THIS OR THAT is fair**: the two numbers always differ by at least 8 %, so the answer is never a coin toss.
- **RANK IT difficulty works on every topic**: Easy / Medium / Hard still control how close the numbers are; for topics with a narrow range the search relaxes by itself instead of ignoring the level.
- Existing rounds, scoring, hint, timer, Autopilot, HOME cards: unchanged.

## Adding more questions yourself
Open `server/arcade/games/hilo-data.js`. Every topic is a block (`## NAME`, header lines, then `emoji|name|value` per line). Add a line to a block, or copy a block to make a new topic (at least 6 items). Numbers are approximate real-world figures; the real numbers are shown after each round.
