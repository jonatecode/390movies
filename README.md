# The Changer

**A cinematic, mobile-friendly catalog of a 400-disc home-theater carousel (Sony DVP-CX995V), built as a zero-dependency static site.**

> **Live site:** `https://jonatecode.github.io/390movies/`

---

## Table of contents

1. [Overview](#overview)
2. [Goals and non-goals](#goals-and-non-goals)
3. [Features](#features)
4. [Architecture](#architecture)
5. [Data model](#data-model)
6. [Design decisions](#design-decisions)
7. [Getting started](#getting-started)
8. [Deployment](#deployment)
9. [Maintaining the catalog](#maintaining-the-catalog)
10. [Quality, accessibility and testing](#quality-accessibility-and-testing)
11. [Known limitations](#known-limitations)
12. [How AI was used](#how-ai-was-used)
13. [Roadmap](#roadmap)
14. [Licensing and attribution](#licensing-and-attribution)

---

## Overview

A home-theater disc changer holds hundreds of discs, but its on-screen menu shows little more than a slot number. Finding something to watch means scrolling blindly, or remembering what lives where.

**The Changer** turns that list into a browsable, searchable website. Every disc is a tile, organized by its slot number. Tapping a tile opens a detail view with the year, director, runtime and a short summary. A "Surprise me" button picks tonight's movie at random.

The project began as a spreadsheet of 400 slots (279 titles across 361 occupied slots, because multi-disc sets and series span several slots). It is now a single static page that anyone can open on a phone from the couch.

## Goals and non-goals

### Goals

| # | Goal | How it is met |
|---|------|---------------|
| G1 | **Make the collection browsable** by genre, title and slot number | Filter bar, live search, section layout by slot range |
| G2 | **Look like a creative-agency site, not a template** | Editorial typography, asymmetric tiles, hand-drawn details, grain texture, no stock gradients |
| G3 | **Work on a phone** | Responsive grid, safe-area handling, swipeable filter bar, full-screen detail view |
| G4 | **Be maintainable by a non-programmer** | One file, no build step, commented edit points, one-line-per-disc data |
| G5 | **Cost nothing to run** | Static site on GitHub Pages; no server, database or API keys |
| G6 | **Support cover art added later** | Convention-based image loading with graceful fallback |

### Non-goals

- **No user accounts, ratings or watch history.** This is a catalog, not a streaming service.
- **No playback or hardware control.** It does not talk to the disc changer.
- **No build tooling or framework.** The overhead is not justified for one page of data.
- **No automatic poster fetching.** Cover images are added deliberately by the owner.

## Features

- **Slot-ordered catalog** of the full carousel, grouped into four slot ranges (1-100, 101-200, 201-300, 301-400).
- **Genre filters:** Action, Animation, Family, Musicals, Sci-Fi, Star Trek TV, Soundtracks.
- **Live search** across all titles.
- **"Surprise me"** random picker that respects the active filter.
- **Detail view** with year, director (or composer for soundtracks), runtime, summary, rating, disc count and a trailer link.
- **Carousel position strip** showing where a disc sits among all 400 slots and which slots are filled.
- **Cover image slots:** drop a file named after a disc's first slot into `covers/` and the tile switches from typographic sleeve to artwork.
- **Soundtracks render as round discs**, a small visual cue that they are CDs.
- **Self-updating statistics** (discs loaded, titles, slots free) computed from the data.

## Architecture

The entire application lives in one file, `index.html`, split into three layers.

```mermaid
flowchart LR
    A[Owner's spreadsheet<br/>CSV of 400 slots] -->|cleaned and normalized| B[(Disc list D<br/>title, slots, rating, genre)]
    B --> C[Render tiles<br/>grouped by slot range]
    C --> D{User clicks a tile}
    D --> E{Built-in summary<br/>S exists?}
    E -->|yes| F[Detail view<br/>instant, offline]
    E -->|no| G[Wikipedia API lookup]
    G -->|cached in localStorage| F
    H[covers/SLOT.jpg] -.optional.-> C
    H -.optional.-> F
```

| Layer | Responsibility |
|-------|----------------|
| **HTML** | Page skeleton: hero, sticky filter bar, empty containers, detail dialog |
| **CSS** | Design tokens (CSS variables), grid layout, tile styling, responsive rules, motion |
| **JavaScript** | Data, tile generation, filtering, search, random pick, detail view, cover loading, Wikipedia lookup |

**External dependencies (all optional at runtime):**

| Dependency | Purpose | If unavailable |
|------------|---------|----------------|
| Google Fonts (Fraunces, Barlow Condensed) | Typography | Falls back to Georgia / Arial Narrow |
| Wikipedia API | Details for discs without a built-in summary | Detail view shows a link to search Wikipedia |
| YouTube search link | Trailer button | Link opens in a new tab; page unaffected |

## Data model

### Disc list (`const D`)

One entry per disc or set:

```js
["Aladdin", 103, 104, "G", "N"],
// [ title, firstSlot, lastSlot, rating, genreCode ]
```

| Field | Notes |
|-------|-------|
| `title` | A `" - "` splits a series name from the title on the tile |
| `firstSlot` / `lastSlot` | Same number for a single disc; a range for multi-disc sets |
| `rating` | `G`, `PG`, `PG-13`, `R`, `NR`, or empty |
| `genreCode` | See below |

| Code | Genre | Code | Genre |
|------|-------|------|-------|
| `A` | Action | `S` | Sci-Fi |
| `N` | Animation | `T` | Star Trek TV |
| `F` | Family | `K` | Soundtracks |
| `M` | Musicals | | |

### Built-in summaries (`const S`)

Keyed by the disc's first slot:

```js
2: [1978, "John Landis", 109, "The rowdy brothers of Delta Tau Chi..."],
// slot: [ year, director, runtimeMinutes, summary ]
```

Use `0` for an unknown year or runtime and `""` for no director. Discs with no entry fall back to a live Wikipedia lookup.

### Cover images

```
covers/<firstSlot>.jpg      (also supports .png and .webp)
```

`cover-filenames.csv` lists the exact filename for every title.

## Design decisions

**Why a single static file?**
The audience is one household. A framework, bundler or backend would add maintenance cost with no user benefit. One file means one thing to upload, and nothing to break between deploys.

**Why typographic tiles instead of fetched posters?**
Reliable poster sources require API keys and licensing decisions. Treating the title as the artwork made the page look intentional on day one, and the cover convention lets the owner add real art incrementally.

**Why slot-number-driven sections?**
The owner's physical mental model is the slot number, so sections, tile order and the position strip all follow it.

**Why a hybrid of built-in and live data?**
Built-in summaries are fast, work offline and never mismatch. Live Wikipedia lookups give broad coverage without hand-writing every entry. Lookups are cached in `localStorage` to limit repeat requests.

**Why plain "edit this line" data?**
The owner is not a programmer. Each disc is one self-contained line with a comment block explaining how to add, remove or swap one.

**Design direction.**
Inspired by dark, cinematic streaming interfaces and editorial movie-profile layouts (see credits). Deliberate departures from a template look: tiles of varying size and slight rotation, outlined oversized numerals, a hand-drawn underline, film grain, and tilted "ticket stub" accents.

## Getting started

No installation is required.

```bash
# 1. Get the code
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# 2. Open it
open index.html          # macOS
# or double-click index.html in your file manager
```

To preview with a local server (useful for testing the `covers/` folder):

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Deployment

The site is hosted on **GitHub Pages**.

1. Push `index.html` (and optionally `covers/`) to the repository root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. The site goes live at `https://<your-username>.github.io/<repo-name>/` after a minute or two.

A custom domain can be added in the same Pages settings screen.

## Maintaining the catalog

Search `index.html` for **`EDIT HERE`**.

| Task | Where | What to do |
|------|-------|-----------|
| Add a disc | `EDIT HERE (1 of 2)` | Copy a line in the disc list, change the values |
| Remove a disc | `EDIT HERE (1 of 2)` | Delete its line |
| Add or edit a summary | `EDIT HERE (2 of 2)` | Copy a line, change the slot and text |
| Swap a disc in a slot | Both lists | Update the disc line **and** the slot's summary line (or delete it) |
| Add cover art | `covers/` folder | Upload `covers/<firstSlot>.jpg` |

Counts, section headings, filters and empty-slot notes update automatically. Keep every quote mark, comma and bracket intact when editing.

## Quality, accessibility and testing

**Accessibility**
- Tiles are keyboard-focusable (`Tab`) and open with `Enter` or `Space`; `Esc` closes the detail view.
- Each tile has an accessible label.
- Motion is disabled for users who prefer reduced motion.
- Text and background colors were chosen for strong contrast on every genre tile.

**Responsiveness**
- Fluid grid (`auto-fill` with a minimum tile width), viewport-relative type, and `safe-area-inset` padding for notched phones.
- Below 700px the filter bar becomes a single swipeable row.

**Testing performed**
- JavaScript syntax validated with `node --check` after each change.
- Data transformations (CSV parsing, merging multi-disc sets, typo correction) were scripted rather than done by hand, and totals were checked (279 titles, 361 occupied slots).

**Testing not yet performed**
- No automated test suite.
- No formal device matrix; real-phone checks were done manually by the owner.
- No Lighthouse or screen-reader audit.

## Known limitations

- **Wikipedia lookups can mismatch.** Search-based matching can pick the wrong film for generic titles, and some obscure discs return nothing. The detail view names the matched article so mismatches are visible.
- **About 46 titles have no built-in summary** and rely on the lookup.
- **Built-in summaries were AI-drafted** (see below) and have not each been checked against a primary source.
- **The catalog is public.** On the free GitHub Pages tier the repository, and therefore the list, is visible to anyone with the link.
- **Cover images are not bundled.** They must be added by the owner.

## How AI was used

This project was built through **human-AI pair programming** with Claude (Anthropic). The aim of this section is transparency about who decided what.

### Division of responsibility

| Area | Human (owner) | AI (Claude) |
|------|---------------|-------------|
| **Problem and goals** | Defined the need, audience and constraints | Asked clarifying questions; restated goals |
| **Source data** | Supplied the 400-slot spreadsheet | Parsed the CSV, normalized genres, merged multi-disc sets, fixed typos |
| **Design direction** | Chose reference sites, set the "sophisticated, hand-crafted, not a template" brief | Proposed and implemented the visual system |
| **Code** | Reviewed behavior and requested changes | Wrote the HTML, CSS and JavaScript |
| **Content** | Provided the titles and decided what to include | Drafted summaries, years, directors and runtimes |
| **Deployment** | Created the GitHub account and repository | Wrote step-by-step publishing instructions |
| **Acceptance** | Decided what shipped | Fixed issues raised during review |

### Workflow

1. **Brief and references.** The owner shared the spreadsheet and two reference screenshots, and described the aesthetic in words.
2. **First build.** The AI produced a complete page, then explained the code in beginner terms.
3. **Iteration by request.** Each round added one capability: typo fixes, cover slots, detail view, built-in summaries, mobile fixes, maintenance comments.
4. **Self-review.** When asked about mobile support, the AI re-inspected its own work and found and fixed two real layout issues (a strip that could overflow on narrow screens, and a filter bar that wrapped into several rows).
5. **Human check on the live site** before each update was published.

### Verification and risks

| Risk | Mitigation |
|------|-----------|
| **Fabricated details in summaries.** Language models can state plausible but wrong facts | Titles the model could not confidently identify were deliberately skipped and left to the live lookup. Corrections were made when errors were spotted. Owners are encouraged to spot-check |
| **Wrong live-lookup matches** | The source article is shown in the detail view |
| **Unreviewed generated code** | Syntax checks on each build; the file is small enough to read end to end; comments mark every intended edit point |
| **Silent changes to the owner's data** | Typo corrections were listed explicitly, and the original CSV is preserved |

### Lessons learned

- **Specific briefs beat vague ones.** "Not a template, hand-crafted, asymmetric" produced better output than "make it look nice."
- **Small rounds beat big ones.** Adding summaries one carousel section at a time kept quality higher than a single bulk pass.
- **Ask the AI to audit itself.** A direct question about mobile support surfaced bugs that a visual review might have missed.
- **Plan for the human maintainer.** Optimizing for "someone who has never deployed a site" shaped the single-file, commented, no-build architecture.

## Roadmap

- [ ] Verify each built-in summary against a primary source
- [ ] Add cover art for all titles
- [ ] Fill in the remaining discs that use the live lookup
- [ ] Remember filter and scroll position when closing the detail view
- [ ] Add a Lighthouse accessibility and performance pass
- [ ] Optional "mark as watched" using `localStorage`
- [ ] Add a lightweight automated check that validates the disc list (duplicate slots, bad genre codes)

## Licensing and attribution

**Code.** Add a `LICENSE` file of your choice before inviting reuse. MIT is a common default for personal projects.

**Fonts.** [Fraunces](https://fonts.google.com/specimen/Fraunces) and [Barlow Condensed](https://fonts.google.com/specimen/Barlow+Condensed), both under the SIL Open Font License, served by Google Fonts.

**Text from Wikipedia.** Summaries fetched live come from Wikipedia and are available under CC BY-SA. The detail view links to the source article.

**Cover art.** Movie posters and cover art belong to their respective owners. If you add them, keep a notice stating they are shown for non-commercial, personal and educational purposes, and provide a way for rights holders to request removal.

**Design inspiration.** A dark streaming-catalog interface and an editorial movie-profile layout. No assets were copied from either.

---

*Built as a portfolio project: a small, real problem, solved end to end, from raw spreadsheet to live site.*
