# Tamizdat from memory — project memory

Where the game stands and what is left to do. Update this file at the end of each work session.

_Last updated: 8 December 2026_

## What it is

A memory (pairs) game for Tamizdat Review: find the matching tamizdat book covers before the clock runs out. One self-contained `index.html`, to be embedded on tamizdatproject.org. Built on the structure of the timeline game ([new-tamizdat-timeline](https://github.com/TonLeon/new-tamizdat-timeline)) and follows `tamizdat-design-system.md`.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game: styles, settings, book data, texts (RU/EN), logic |
| `covers/` | 25 cover images — the archive site's own image files |
| `card_back.webp` | Back of every card — **placeholder** |
| `tamizdat_memory_books.csv` | All book metadata: the game's texts (`game_…`) + the archive's full records (`site_…`) |
| `tamizdat-design-system.md` | The site's design system |
| `excelsior-lt-std-3.ttf` | Licensed font, **not in git** — local fallback only; ask Tamizdat for it |

To run locally: `python3 -m http.server 8765` in this folder, then open http://localhost:8765. (Font "CORS" errors in the console are expected locally; the site serves its fonts only to its own pages.)

## Decisions made

- **Screens:** landing (title, intro, Play / How to play) → rules with an auto-playing demo → choose level → game → win screen with the books, or a "time is up" bar.
- **Language switcher** EN/RU top right, as in the timeline game.
- **Levels** (all in the settings block at the top of `index.html`):

  | Level | Pairs | Cards | Time | Preview |
  |---|---|---|---|---|
  | Easy | 10 | 20 (5×4) | 1:15 | 4 s |
  | Medium | 16 | 32 (8×4) | 2:00 | 5 s |
  | Hard | 24 | 48 (12×4 / 8×6) | 3:00 | 6 s |

  Pair counts were chosen so the table always fills whole rows; the layout only uses column counts that divide the number of cards.
- **Opening sequence:** covers shown face up (pairs side by side) → gathered into a stack in the centre and turned over → dealt in random order. "Start now" skips the preview. The clock starts on the first card turned, not when the deal ends.
- **Countdown:** win = all pairs found in time. Last 10 seconds the clock turns red. Mismatched cards turn back after 0.7 s (a third tap turns them back at once).
- **Phones** (device screen's shorter side < 600 px): only the easy level; medium and hard are shown locked, "on a computer or tablet", as a teaser. The levels screen is kept on phones on purpose.
- **Win screen:** time, moves, best time; "Books from your game" — tap a cover for a pop-up (title, author, year, place, publisher, short description, link to the book in the archive); a link to the whole archive below.
- **Best times** are stored per level in the browser (localStorage), not shared between players.
- **Book texts:** archive fields copied from each record; short descriptions written by us in RU and EN (not copied from the archive).
- Local additions to the design system (report to Tamizdat): accent `#3e69b7`, signal red `#b3322b`, focus ring — same as the timeline game.

## Left to do

1. **Playtest the time limits** (1:15 / 2:00 / 3:00), especially easy on phones and hard on desktop. Aim for ~70–80% wins on easy and ~30–40% on hard; adjust in the settings block.
2. **Review the book descriptions** with the team — least certain: Demin (*Перекрестки судеб*), Prussakov (*Ни СССР, ни США*), Lepky (*Крутіж*).
3. **Report two archive data issues:** *Другие берега* listed as "Ardis, Ann Arbor, 1954" (Ardis was founded in 1971; first edition New York, 1954); Prussakov's publisher "Times Newspapers" looks doubtful.
4. **Replace the card back** (`card_back.webp`).
5. **Decide on the prize postcard.** Proposed: a postcard in the timeline game's series style (dark background, big Excelsior title, new stamp "№ 2") with a fan of covers from the player's own game, and the player's time on the postmark; turn over + download, winners only. Still to decide.
6. **CSV ↔ game:** the game reads its own copy of the book texts in `index.html` (`BOOKS` block); edits in the CSV must be copied over by hand. Option: make the game load the CSV (it must then sit next to `index.html` on the site).
7. **Test embedded on the real site, on a real phone** — the browser bars and the site header take height; only a bare 390×844 screen has been tested.
8. **Deploy:** images use relative paths (`covers/…`, `card_back.webp`) — they must sit next to the HTML on the site, or the paths must change.
9. Optional: `booksOnLose` setting exists but does nothing yet (show the books after a lost game too?).
