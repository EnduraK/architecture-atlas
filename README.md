# Architecture Atlas

705 buildings across 11,500 years, from Göbekli Tepe to today.

[![Architecture Atlas: the Gherkin standing among its real neighbours in London](og.jpg)](https://endurak-architecture-atlas.static.hf.space/)

**[Open the live site](https://endurak-architecture-atlas.static.hf.space/)**

## What it shows

- 79 buildings in 3D on one street, so you can compare a pyramid with a skyscraper.
- 630 more on a world map.
- Any building in your hands: turn it, cut it open, take it apart, and press a piece to read what it does.
- Search a piece, such as "dome" or "arch", across all 79 buildings.
- Buildings standing among their real neighbours, using open city maps.
- A race through time, a quiz and a question box.

## How it was made

The idea, the rules and the decisions are mine. The code was written with AI (Claude) under my direction. I studied architecture before computing, and this joins the two. Next, I rebuild it in my own code.

The rule for the 630 map buildings: a year or a height appears only when Wikidata and Wikipedia agree on it. 2,086 candidates were checked.

## How it works

It is plain JavaScript and Three.js. There is no build step and no framework.

| File | Job |
|---|---|
| `data.js` | The 79 buildings: heights, dates and facts |
| `models.js` | Builds each one from simple solids, in metres |
| `days.js` | A building for the days of the year, where two sources agree on the date |
| `people.js` | The architects, two sources each |
| `parts.js` | The name and the job of every piece, the kinds across the 79 buildings |
| `more.js` | The 630 map buildings |
| `m0.json` to `m8.json`, `c0.json` to `c6.json` | The real cities around them |
| `map1.js`, `map2.js` | Country shapes |
| `studio.js` | Light and shadow |
| `app.js` | The street, the race, the map and the quiz |

## Run it yourself

```
git clone https://github.com/EnduraK/architecture-atlas
cd architecture-atlas
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Sources

- Heights and dates: Wikipedia and Wikidata, read 23 December 2026
- Second check on the map buildings: Wikipedia's fact boxes, through DBpedia
- City surroundings: Overture Maps, December 2026, and © OpenStreetMap contributors, under the Open Database Licence (ODbL)
- Country shapes: Natural Earth

Each source keeps its own licence.

## Rights

© 2026 Khalik Oketokoun. All rights reserved. You may read the code and share links to the site. You may not copy, republish or sell it without written permission. Data from the sources above stays under its own licence.
