# Lamplight

A calm, single-file EPUB reader built around RSVP (Rapid Serial Visual Presentation) reading — one word (or a small chunk of words) flashed at a time — plus a conventional paginated/scroll reading mode for when you'd rather read normally. Everything runs client-side: no account, no server, no analytics. Your books and progress live only on your device.

## Web preview books

Web visitors land directly on the shelf with three bundled classics: **Frankenstein**, **A Christmas Carol**, and **Dracula**. Both normal and RSVP reading work immediately, without an upload or external download. The texts and their Project Gutenberg notices are retained in `books-data.js`.

**Your room → Add starter shelf** (or **Add starter shelf** on an empty shelf) loads 11 more free classics on demand from `starter-books.js`: The Time Machine, The War of the Worlds, The Island of Doctor Moreau, Dr. Jekyll and Mr. Hyde, The Picture of Dorian Gray, The Turn of the Screw, The Great Gatsby, Anne of Green Gables, and The Wind in the Willows (Standard Ebooks CC0 editions, credited in each book), plus Carmilla and The Yellow Wallpaper (Project Gutenberg, notices retained). With Frankenstein they form a 12-book starter shelf. Adding it never touches existing books or progress, and already-present titles are skipped.

Samples are added once to an empty browser library. Existing personal libraries are left alone, progress persists normally, and deleted samples stay deleted. **Your room (the light button) → Restore sample books** (or **Try sample books** on an empty shelf) restores missing titles without resetting existing progress. The intro is described below.

### The intro and the tips
The intro starts in the dark with **Turn on the light**, then sets up the light, radio, reading pace, pages and books, one card each, with the real shelf behind it. It can be skipped at any point. Phone app builds show it once, with books to pick from. On the web people go straight to the shelf, and **Your room → Replay intro** opens it.

Tips point at real buttons, once per screen: the shelf, speed reading and pages. They also show on the web. To add one for a new feature, add it to `TIPS` with `isNew: true`, take `isNew` off the older ones and make `TIPS_AGE` one higher. People who saw the older tips then only get the new ones. The intro's steps are in `INTRO_STEPS`, and what each shows is in `introParts`.

## What it does

- **Import EPUBs** from the device's file picker. Cover art, metadata, chapter list, and word stream are all extracted client-side (via `epub.js` + `JSZip`) and stored locally.
- **RSVP reading mode** — flashes words at a configurable speed (words per minute), with adjustable chunk size (1–3 words), a focus-marker style (highlight / notch / underline) on the optimal recognition point of each word, scrub-to-rewind while paused, and double-tap-to-seek ±10 words while playing.
- **Normal reading mode** — laid out like a book: indented paragraphs, short lines, and two facing pages when the screen is wide enough. A chapter is poured into CSS columns and each column is a page (`makePager`), so lines are never cut or skipped. Pages turn under your finger (flip, slide or fade), or the whole book scrolls. Every chapter opens on its own page with an ASCII drawing (`DRAWINGS`, plain keyboard characters, easy to add to) and the lettering from the book's spine. The room comes along: the light falls on the paper (tap it to switch it off), and the cat trots along the shelf as you read. **Aa → Show the room** hides all of it.
- **The radio** — the little radio under the cat plays five stations: rain, fire, sea, crickets and lofi. Tap it, then tap a station or slide the needle. In a book it is the radio button at the top. Until you pick a station it plays what goes with the light. Everything is made in code (`RECIPES` for the four sounds, `makeTune` for the lofi, whose chords and drums come from Lofi Rooms), so there are no sound files. A lofi tune lasts about a minute and the next one is always a little different. It keeps going when you switch tabs, and it asks an iPhone to play it on silent and with the screen locked (needs iOS 17.5 or newer for the lock screen). The sleep timer fades it out over the last minute. Easy settings: `soundVolume`, `lofiDrums`, `radioStatic` and `radioKeepsPlaying` in `KNOBS`; `STATIONS` is the order on the dial; the drawing is `RADIO_ART`.
- **Four built-in reading themes** (Night, Lamplight, Day, Campfire) each pairing a color palette with an animated "sky" (stars, clouds, campfire, or a pull-cord lamp), plus nine additional flat-color palettes ("More colors"). Every theme's interactive fixture (moon/sun/lamp/fire) can be press-and-pulled like a real fixture for a bit of tactile delight.
- **Reading stats** (the flame, top right) — today's words against your goal, a daily streak, the week and the month, all derived from a local activity log. Pages count too, if you stay on them long enough to have read them.
- **Shelf** — one dock at the bottom: add a book, continue the one you're reading, and change the room. Tap a book to open it, hold it for its card (rename, change spine, delete). When there are too many books for one shelf, up to three appear.
- **Spines** — a book whose title is in `SPINE_LOOKS` wears that design. The starter shelf has its own set in `STARTER_LOOKS`. Any other book gets one made for it, with or without a cover picture, and **Change spine → Shuffle** makes more. The designs come from the Digital Bookshelf widget.
- **Cats** — one lives on the shelf under each light, and sits on your place in the book while you're paused. Tap it to wake it. Tap the lamp, moon, sun or fire and the lights go out.
- **Highlights** — hold a word on a page. Tap a highlight to remove or copy it. They are listed in Contents.
- **Search** (**Contents → Find in this book**, Ctrl+F or Cmd+F, or hold a word and tap **Find**): capitals, accents and punctuation don't matter, and what you type has to begin a word. The pixel map shows where in the book it is said; tap it to go there. **Read so far** hides everything after your page. While you look at a result your own page is kept: **Back to my page** returns to it, the ✕ stays, and reading on for `peekWords` words stays too. Nothing is saved. Easy settings: `findColumns` and `peekWords` in `KNOBS`. The code is `findInBook()` and `FindInBook`.
- Each book opens the way you last read it: speed reading or pages.
- **Backup** (**Your room → Backup**): saves the whole shelf to one file and loads it back on the same or another device, with no account. The file holds every book with its cover, spine, place and highlights, plus reading days, word goal, light, letters and other settings. Loading one only adds: books you already have are joined, highlights are kept from both, and you choose whether your place moves to the furthest one. Loading it twice changes nothing. A damaged, cut short or newer file is refused before anything changes. Easy settings: `backupName` and `boxBooks` in `KNOBS`.
- **Sleep timer** with preset durations (15/30/45/60 min) that pauses playback when it elapses.
- **A one-time intro** where you turn on the light, then set up your light, radio, reading pace, pages and books in your real room. Short tips then point out the rest.
- **Small-screen landscape**: on a phone turned sideways the speed ruler and the play buttons sit side by side.

## The promo page

`about/` is the page that introduces Lamplight, live at [heycristobal.com/Lamplight/about/](https://heycristobal.com/Lamplight/about/). It is one file, `about/index.html`, and borrows the app's fonts and icon. The headline, first light, reading speed and shelf books are in `KNOBS` at the top; the rest of the words are plain HTML under "THE PAGE". The lamp, cats, spines and sounds are copies of the app's, so a change to them in the app does not reach this page by itself. `app-screen.webp` is the picture in the tablet and `share.jpg` is the picture people see when the link is shared.

## Architecture

Everything lives in a single `index.html`. No build step, no bundler. All third-party dependencies are vendored locally (`vendor/`, `fonts/`, `fonts.css`) — nothing loads from a CDN at runtime, so the app works fully offline once the folder is served.

- **UI**: React 18 (vendored UMD build, `vendor/react.production.min.js` + `vendor/react-dom.production.min.js`) written entirely as `React.createElement(...)` calls — there's no JSX transpilation step, so components are plain functions returning nested `createElement` trees. Styling is Tailwind via the vendored play-CDN script (`vendor/tailwind.js`, does its JIT compilation in-browser same as before, just loaded from disk instead of `cdn.tailwindcss.com`), plus a `<style>` block for anything Tailwind can't express (custom keyframes, `::first-letter` drop caps, slider thumbs, etc.). Fonts (Fraunces, Inter, IBM Plex Mono, Lexend, Atkinson Hyperlegible, OpenDyslexic, and twelve display faces for the book spines) are self-hosted woff2/woff files under `fonts/`, referenced from `fonts.css`.
- **EPUB parsing**: `epub.js` (via a global `window.ePub`) reads spine items, extracts plain text per chapter, strips `<style>`/`<script>` tags, splits it into a flat word array (with a special `PARA_BREAK` sentinel marking paragraph boundaries), and pulls chapter titles from the parsed navigation/TOC matched against spine hrefs.
- **State**: one big function component (`App`). No external state library — everything is `useState`/`useEffect`/`useRef`, with a handful of module-level pure helper functions above the component (word-timing math, color math, template/theme lookups, etc.).
- **Persistence**: two local stores, both scoped entirely to the browser/WebView:
  - **IndexedDB** (`lamplight_local_db`, store `books`, keyed by `id`) — the actual book records: title, author, cover (data URL), word array, chapters, and reading progress (a word index). This is the only place book text lives.
  - **localStorage** — three small JSON blobs: `lamplight_settings_v1` (all user preferences — theme, font, wpm, layout toggles, etc.), `lamplight_stats_v1` (lifetime words read + a per-day `{words, wpmSum}` map for the streak/chart), and one-off flags (`lamplight_intro_seen_v1`, `lamplight_coach_seen_v1`, `lamplight_web_samples_v1`) that gate the intro, the tips and web sample-book seeding. Backup also remembers the day of your last one in `lamplight_last_backup_v1`.
- **Native bridge (optional)**: a few hooks are written defensively for a Capacitor wrapper if one is ever added — haptics (`window.Capacitor?.Plugins?.Haptics`, falling back to `navigator.vibrate`) and a `lamplight-volume` custom window event a native shell could dispatch to bump reading speed from hardware volume buttons. Neither is required for the web app to work; they're just no-ops without a native layer.

## Key files/sections to know if you're editing this

- `KNOBS` (top of the script) — the easy settings: how long the cat stays up, cat size, light pixel size, how dark lights-out is, sound volume, most shelves, shelf wood colours, and for pages: line length, line height, light strength and turning speed.
- `SPINE_LOOKS` — one line per book spine: colours, lettering, pattern and little picture.
- `BACKUP` (search for `BACKUP: puts`): how a backup is written, checked and unpacked. If you ever save something new with a book, add it to `cleanBook` too, and new settings to `SETTING_RULES`, or they won't come back from a backup. Raise `BACKUP_VERSION` only if older Lamplights could no longer read the file.
- `CATS` — the pixel cats and which light each one lives under.
- The interface pieces (`Sheet`, `Seg`, `Toggle`, `Slide`, `PixelIcon`) sit just above `App`, and the screens built from them are under the `SCREENS` heading inside it. Their styles are under `INTERFACE` in the `<style>` block.

- `THEMES` — the six font-family options (Serif/Mono/Sans/Lexend/Atkinson/Dyslexic) shown in the font picker.
- `READING_PRESETS` / `READING_EXTRAS` — the reading color themes. Presets pair a palette with a "sky" (animated background scene); extras are palette-only and reuse whatever sky is already active.
- `readingThemeTokens()` — turns one theme object into the full token set a component actually consumes (`bg`, `ink`, `pivot`, `chip`, `panel`, etc.). If you add a new theme, you only need `bg`/`ink`/`accent`/`sky` — this function derives the rest.
- `renderRichSegment()` — turns the flat word array back into paragraphs/headings for normal reading mode (drop caps, chapter counters, paragraph breaks).
- `getRsvpChunk()` / `rsvpWordDelay()` — the RSVP timing engine: how many words to flash together, and how long to hold each one (punctuation and word length both adjust the hold time).

## Local development

There's nothing to install. Serve the folder with any static file server (e.g. `python3 -m http.server`) and open it — required for PDF import, which loads `vendor/pdfjs/pdf.min.mjs` as an ES module and won't run over a bare `file://` URL in most browsers. `books-data.js` (referenced but not required to exist) can optionally define `window.CURATED_BOOKS` — an array of pre-bundled starter books offered in the intro.