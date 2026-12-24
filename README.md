# Kavish Maths

The website of Sunassee Kavish's Maths and Add Maths tuition: Grades 7 to 13, face to face in Gentilly, Moka, or online. Five pages (Home, Classes, Results, Notes, Contact), one stylesheet and one script, no libraries, nothing to build.

**Live:** https://webluxe.github.io/kavish-maths/

To see it on this computer: `npm run serve`, then open http://localhost:4824. It is published by GitHub Pages from the `main` branch: whatever is pushed there is live a minute later.

- **Title card.** A first visit opens on the name, in a little over five seconds. The lines it is set on are laid first (baseline, cap height, a ruler); KAVISH is drawn on them as outlines, in a drifting field of formulas (the `MATHS` list), while the camera tracks along it; the camera pulls back, the formulas are pulled into the name and light fills the letters, throwing off beams and sparks; the name is held, lit, while a rule under it fills and the count in the corner completes; then it is flown through, in by the stem of the I, with the page coming forward behind it. It is drawn on a canvas. A key, a click or a tap hurries it along (the corner says so), and with reduced motion there is no card at all.
- **Notes.** `notes.html` lists the chapters in `assets/data/chapters.json`, by course. A chapter opens in a reader on the page: Kavish's own PDFs are drawn page by page (PDF.js, fetched only when one is opened) and written notes are set as a sheet of text. `notes.html#add-maths/10` links straight to a chapter.
- **Adding Kavish's notes** is described below: put the PDF in `assets/notes/<course>/`, run `npm run chapters`.
- **One scroll, one section.** Every section is exactly one screen, and one turn of the wheel, one swipe or one key press lands on the next. A wide window (1024 by 560 or more) has the deck; phones, upright tablets and narrow windows have their own one-screen layouts, where sets of cards, the timetable and the chapters go sideways: one swipe is one column, and with a mouse they can be dragged or moved with the arrow buttons. Only a phone on its side, or a very low window, scrolls freely. On touch screens the browser does the locking (`<main>` scrolls, with scroll snapping).
- **What grade are you in?** The home page shows a grade's classes, seats and notes, from the same `SLOTS` list as the timetable. A class, a format or a grade chosen there is already filled in on the booking form.
- **Nothing is fetched from elsewhere.** The two typefaces (Archivo and Inter Tight, Open Font License) are in `fonts/`, the pictures are WebP, and `img/og-2027.jpg` is the picture shown when a link is shared.

## Changing things

Everything is plain files: five pages, `site.css` and `site.js`. There is nothing to build.

- **Words, numbers, prices, reviews:** in the `.html` files. **The facts come from the 2027 leaflet** (name, BSc, PGCE, Grades 7 to 13, face to face in Gentilly, Moka, or online, 5923 8436).
- **The timetable:** the `SLOTS` list at the top of `site.js`. It is empty until the real classes are known, and the site says "Ask for times". Put the classes in, and the timetable on Classes and the seats on Home appear by themselves.
- **The WhatsApp number:** `WHATSAPP` at the top of `site.js`, and the `wa.me/…` links in the pages.
- **The title card:** in `site.js`, look for `const CARD`. `CARD = false` turns it off (a first visit then opens the way a change of page does). `WORD` is the name. `T_LEAD`, `T_DRAFT`, `T_HOLD` and `T_DIVE` are its times in seconds: for a shorter card, lower `T_DRAFT` and `T_HOLD`. `SUB`, a few lines further down, is the three small lines under the name. If the name changes, `img/og-2027.jpg` (the picture shown when a link is shared) should be made again.
- **Pictures:** in `img/`. `sculpture.webp` in the hero stands in until there is a real photo of Kavish: a cut-out or a plain light backdrop, 1000 by 1500, works best. The comment above `hero__pic` in `index.html` says how to put it in; the maths signs then float behind it.
- **After changing `site.css` or `site.js`:** raise the number in `site.css?v=…` and `site.js?v=…` in the pages, so that browsers fetch the new file.
- **Check it still works:** `npm test` (needs Edge or Chrome) opens every page at desktop and phone sizes and tries the title card, the page changes and the notes reader.
- **The Results page is a sample.** Its numbers and reviews are made up and say so on the page, and search engines are told to skip it. When the real ones are in: put them in `results.html`, take out the `demo` labels and the words "sample", and remove the `robots` line at the top.
- **Still to come from Kavish:** a photo, class times, fees, real results and reviews. The written notes marked "Sample notes" are samples too.

## Chapters and notes

- **Chapters** are listed in `tools/syllabus.cjs`.
- **Kavish's notes:** put the PDF in `assets/notes/<course>/` named like the chapter (e.g. `assets/notes/o-maths/16-variation.pdf`), or list any file name in that chapter's `files`. Then run `npm run chapters`, which prints which chapters have notes.
- **Written notes** for every chapter are in `tools/notes-demo/<course>.json` (sample notes for now, to be replaced by Kavish's own). The build puts them out as text in `assets/data/notes/<course>.json`, which the site sets as pages on the screen. Run `npm run notes` to turn them into PDFs for this site as well (needs Edge or Chrome).
- **Every chapter without a PDF** gets a labelled two-page sample PDF, made by the build.

## Files

```
*.html        the pages
site.css      how it looks
site.js       everything that moves, the finder, the notes reader, the form
img/ fonts/   pictures and typefaces
assets/data   the chapter list and the written notes (made by npm run chapters)
assets/notes  the PDFs
tools/        the syllabus, the note builders and the tests
```
