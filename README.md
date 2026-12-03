# Magnet Flip

A free magnetic chain puzzle game that plays in the browser: tap a tile to flip it and
its four neighbours, complete a row or column of one colour to snap it away, and chain
the drop for bonus moves.

**Play: https://lkj-droid.github.io/magnet-flip/**

- **Daily Challenge** — one board per day, generated from the UTC date, identical for every
  player in the world, resetting at 00:00 UTC. Finish a run and share your score and a
  **spoiler-free grid of your taps** — one glyph per tap, five to a line, so the shape of the run
  travels without giving anything away. Play on consecutive days to build a **day streak**; 7,
  14, 30, 60, 100 and 365 days each mark a milestone star. Until today's board is played the
  menu's clock counts down to when the streak would end, and the result card names the time the
  next board opens and how far the run fell short of today's best. A **streak freeze** — earned
  on your first daily clear and then every third day of a streak, two held at most — covers one
  missed day on its own; it never adds a day to the streak and it can never be bought.
- **Ladder** — a climb of numbered levels. Each level asks for a quota of lines inside a move
  budget: two lines in sixteen moves at the start, one more line every second level after that
  (up to fourteen at level 25) and one move fewer every fourth. The board is made from the level number, so every player gets the same
  board for a level and a retry is the same puzzle. Clear the quota and spare moves carry into
  the next level (three for one, up to three); fail and one tap retries the same board, with a
  **Play easier** option after three fails in a row.
- **Classic Run** — a fresh random board every time, 20 moves to start, no clock.
- **Look before you tap** — hover a tile (or hold it on a touch screen) and the board shows
  the five faces that tap would leave, with a **gold frame** around any row or column it would
  complete. Lift your finger on the same tile to play it; slide off and nothing is spent. A
  brand-new player also gets a **golden ring** around the best opening tap on their first board.
- **Records** — a line on the result card names a new **best chain** or **longest run**, so a
  run that is not a high score can still set one; the menu's Records link opens the whole book.
- **One tap between modes** — a Classic run that ends before today's board has been played
  finishes its card with **Play today's Daily #N**, so the day's puzzle is one tap away instead
  of a trip back through the menu. A run that set a record (best score, deepest chain or
  longest run) says so in its shared text and labels the button **Share your record**.

No download, no sign-up, no cookies, no analytics, no advertising and no network requests
once the page has loaded. Scores are kept in your own browser's local storage. The page
carries a web app manifest and its own icons, so it can be added to a phone's home screen
from the browser menu and opened like an app — no store and no install file.

The board is drawn as a physical toy: an enamel N/S magnet in each carved well of a cream
lacquer tray, resting on a dark green felt table. Every light in the interface comes from the
same top-left source — rim highlights on the top edge, shadows below, one specular sweep on
each magnet. The game's own artwork, drawn in canvas and CSS; no image files, fonts or
libraries are fetched.

## Contents of this repository

| File | What it is |
| --- | --- |
| `index.html` | The whole game — markup, styles and script in one page |
| `favicon.svg` | The enamel magnet mark |
| `manifest.json` | Web app manifest: name, standalone display, colours and icons |
| `icon-192.png` · `icon-512.png` · `icon-maskable-512.png` | Launcher icons (the maskable copy keeps the mark inside Android's safe circle) |
| `apple-touch-icon.png` | 180×180 icon iOS uses for the home screen |
| `og-cover.png` | 1200×630 social preview card |
| `robots.txt` | Crawler rules |
| `sitemap.xml` | Sitemap for search engines |

## How it works

- 5×5 grid of blue **N** and red **S** enamel magnets.
- A tap flips the chosen tile plus the ones above, below, left and right (three at a corner).
- The line under the board teaches the run one step at a time — the first tap to make on a
  brand-new board, then the search for a near-finished row — so the rule arrives just when it
  is needed.
- Hovering a tile, holding it on a touch screen, or moving the keyboard cursor dry-runs the
  tap: the five new faces are drawn as discs on the tiles and any line that would clear gets a
  gold frame. The preview is the same rule the tap runs, so it can never disagree with the board.
- A full row or column of one colour clears; tiles fall, new tiles drop in from the top, and a
  drop that completes another line chains. A chain runs the board hot — the frame glows, the
  score turns gold and a chain tag appears under the board until it cools (gold from ×3 up).
- Score is `100 × (lines cleared)² × chain step`. A clear pays +2 moves (+3 more on a chain
  step), capped at 30 moves.
- The daily result card draws the run as a tap grid: blank = the tap cleared nothing, blue = one
  line, yellow = two at once, orange = three or more, bolt = the tap chained.
- Records keep the number of finished runs, the deepest chain and the longest run in lines, in
  one extra local-storage key (`magnetflip.records.v1`); nothing is uploaded.
- Ladder levels use the same scoring plus a `200 × level` clear bonus. The session score runs on
  while levels are cleared and starts again after a failed level.

## Running locally

Open `index.html` in a browser — it has no build step and no dependencies. For a realistic
check you can also serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Credits

Original code and artwork. No third-party assets, fonts, libraries or trademarks are used.

## Licence

© 2026 Magnet Flip. All rights reserved.
