# Chess Guide · 国际象棋指南

[简体中文](README.md) | **English**

![Zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
![No build](https://img.shields.io/badge/build-none-blue)
![Five pages](https://img.shields.io/badge/web-5%20pages-lightgrey)
![Local-only data](https://img.shields.io/badge/data-local--only-orange)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

> A beginner-friendly illustrated guide to chess: the board, pieces and notation; recognizing and defending Scholar's Mate; the three replies to the Queen's Gambit; and general opening principles. Key positions are shown with inline boards.

![Chess Guide home page screenshot (Chinese UI)](https://cdn.jsdelivr.net/gh/isnotry/chess-guide@main/docs/screenshot.png)

**[Open it online](https://kingsir.work/chess-guide/)**

---

## What it is

Chess Guide is a static five-page site: a home page plus four topic guides — basics, quick-mate defense, Queen's Gambit replies, and opening principles. Each position is broken down into "what was played, what the board looks like, what both sides are thinking, and where the boundary is."

All five pages are standalone single-file HTML documents with inline styles and scripts. There is no build step and no external runtime request; open `index.html` and read offline. Board positions are rendered by an inline script from a matrix — no images or chess library are loaded.

## Features

- **One entry, four topics** —— the home page orders topic cards as basics, quick-mate defense, gambit replies, and principles, each with a one-line claim and its core ideas.
- **Click a step, watch the pieces move** —— every position comes with a plain-language step table: click any row and the pieces slide to that position; "Prev / Next / Replay" walks it ply by ply, highlighting the origin and destination squares.
- **Boards for every key position** —— an inline 8×8 board places the pieces for each key moment, with the plain-language steps and the algebraic notation side by side.
- **Side-by-side comparison** —— defense versus mate, accepting versus declining a gambit are shown together, so the structural difference of each choice is visible.
- **Expandable, traceable reasoning** —— key claims have an "expand reasoning" block explaining the idea and its limits; numbered sources are listed at the end, and clicking a badge jumps to and highlights the source.
- **Topics link to each other** —— persistent top navigation plus a "Read next" block at the end of each guide; any topic leads to the others.
- **Boundaries, not absolute promises** —— the guide covers mainstream teaching lines without exhausting every variation; complex positions still require study with games and a coach.
- **A four-week practice order** —— the principles topic lays out a progression from development and castling to review.
- **Dark reading layout** —— 720px text width, sticky section navigation, two-column cards and a timeline keep long pages scannable.
- **Adaptive color theme** —— follows the system by default, with a manual toggle that remembers the choice; inline SVG line icons represent the four topics.
- **Zero dependencies, zero upload** —— no backend, no account, no analytics; reading behavior stays on your device.

## Quick start

### Use it online

Click **[Open it online](https://kingsir.work/chess-guide/)** — no install or registration required.

### Run locally

```bash
git clone git@github.com:isnotry/chess-guide.git
cd chess-guide
open index.html
```

## Topics at a glance

| Topic | Scene | Key content | Notes |
|---|---|---|---|
| Basics | Board & movement | Files a–h, ranks 1–8, six piece moves, piece values 1–9 | Learn the shared language before specific moves |
| Basics | Notation & result | Algebraic notation, checkmate / stalemate / draw, castling | Prerequisite for reading boards and move lists |
| Quick mate | Scholar's Mate | 1.e4 e5 2.Bc4 Nc6 3.Qh5 Nf6?? 4.Qxf7# | Queen and bishop converge on f7, mate in four |
| Quick mate | Defense | …g6 chasing the queen / …Qe7 guarding f7; avoid premature …Nf6 | Recognize the queen h5 + bishop c4 warning |
| Quick mate | Fool's Mate contrast | 1.f3 e5 2.g4 Qh4# | Cautionary tale of weakening the kingside pawns |
| Queen's Gambit | Start | 1.d4 d5 2.c4 | Draws the d5 pawn off the center; not a true sacrifice |
| Queen's Gambit | Three replies | …e6 declined / …dxc4 accepted / …c6 Slav | Solid, fast development, or freeing the light-square bishop |
| Principles | Five rules | Center, develop minor pieces, castle early, keep the queen home, sound pawn structure | Rules transfer to any position when lines are forgotten |

## Interface

| Where | Element | What it does |
|---|---|---|
| Home | Four topic cards | Ordered basics, quick mate, gambit, principles; each shows icon, one-line claim and entry |
| Topic page top | Topic switcher | Switches between the guide home and the four topics; all four stay in place and the current one is underlined in the page accent |
| Topic page | Sticky section nav | Jumps to sections and highlights the current one while scrolling |
| Body | Board + plain-language step table | One move per row, plain wording beside the notation, key squares ringed in orange |
| Body | Step-player controls | Replay / Prev / Next plus a step counter, with a line saying what that move does |
| Body | "Expand reasoning" button | Reveals the reason and the limits behind a conclusion |
| End of body | Two "keep reading" cards | Jump straight to the neighbouring topic |
| Footer | GitHub repository link | Opens the source and its documentation |

### Interactions

| Action | Where | Result |
|---|---|---|
| Click or press Enter / Space | "Expand reasoning" button | Opens or closes the explanation |
| Click any table row | Plain-language step table | The pieces walk to that step by the real move; origin dashed, destination ringed |
| Click Replay / Prev / Next | Controls under the board | Reset to the start, step back, step forward |
| Click an R badge | Reasoning tags in body | Jumps to the matching source and highlights it briefly |
| Click a topic name | Topic switcher at top | Opens that topic page |
| Click a section name | Sticky section nav | Scrolls smoothly to that section |
| Scroll the body | Sticky section nav | Highlights the current section |
| Tab key | Links and buttons site-wide | Shows focus; links open with Enter |

## Reading and practice posture

```text
Learn coordinates → guard weak squares → develop by principles → review and adjust
```

- Start with the floor: development, castling, and keeping the queen and kingside pawns calm matter more than memorizing variations.
- Recognition before attack: beginners usually lose in the opening; learn to spot and defend quick mates before hunting your own.
- Principles are defaults: when there is a concrete tactic (capture, check, defense), the tactic takes priority over opening principles.
- Variations are not exhaustive: this guide takes mainstream teaching lines; complex branches are for further study with a database and a coach.

## Data and privacy

The page writes no storage other than the manually chosen light/dark theme, and reads no account information. All content ships with the HTML; there are no runtime network requests.

| Item | Status |
|---|---|
| localStorage | Only the saved theme preference |
| cookie / IndexedDB | Not used |
| Runtime network requests | None — styles, scripts, icons and boards are all inline |
| Data upload | None |
| Analytics | None |

## Directory structure

```text
chess-guide/
├── index.html          # Entry: four topics overview and minimal actions
├── basics.html         # Basics: board, pieces, notation, result, castling
├── mate.html           # Scholar's Mate: line, warning, two defenses, Fool's Mate contrast
├── gambit.html         # Queen's Gambit: idea and Declined, Accepted, Slav replies
├── principles.html     # Opening principles: five rules, example position, four-week plan
├── sitemap.xml         # Sitemap for the five pages
├── robots.txt          # Crawl rules and sitemap address
├── docs/
│   └── screenshot.png   # Real UI screenshot used by the README
├── assets/
│   └── og/             # Per-page Open Graph images
├── LICENSE             # MIT
├── README.md           # Chinese notes
└── README.en.md        # English README
```

## Development notes

- Each page inlines its styles and scripts; when visual tokens change, keep all five pages in sync to avoid drift.
- Topic order is fixed as basics, quick mate, gambit, principles across home cards, top nav, "Read next" blocks and footer links.
- When adding or removing a section, update the sticky nav, scroll highlight and `sitemap.xml` accordingly.
- Board positions live in the `BOARDS` object at the bottom of each page as an 8×8 matrix (uppercase White, lowercase Black, `.` empty); verify each row has eight legal codes when adding a position.
- When adding a reasoning source, add a `.ev` block and `.evref` badge in the body, and a matching entry under `#refs`; do not skip or duplicate numbers.
- If the site address or repository name changes, update canonical, Open Graph, JSON-LD, footer repo links and `sitemap.xml` across all five pages.
- Retake the screenshot after all UI changes; both READMEs reference the same image.

## Browser support

- Current Chrome, Edge, Safari and Firefox; relies on CSS variables, Grid, `position: sticky` and `IntersectionObserver`.
- Opens directly via `file://`; all internal links use relative paths, so the site works from any directory.
- IE is not supported. With JavaScript disabled, reasoning expansion and scroll highlight stop working; text remains readable, but the boards require the script to render.

## License

[MIT](LICENSE) © 2026 isnotry
