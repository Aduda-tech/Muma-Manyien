<div align="center">

# Muma Manyien — Luo New Testament

A complete **Luo-language New Testament** app with chapter navigation, full-text search, bookmarks, a daily verse, and per-book study introductions.

</div>

## About

This app contains the complete **Muma Manyien (New Testament)** in **Dholuo**, transcribed from the *Ratil New Testament*. It includes all 27 books, 260 chapters, and **7,957 verses**, plus the study-note introductions that open each book.

## Features

- **27 books** — Mathayo (Matthew) through Fweny (Revelation)
- **Chapter navigation** with a verse reader
- **Full-text search** across every verse
- **Bookmarks** to save favourite verses
- **Daily verse** (a verse of the day)
- **Book introductions** — author, place/date of writing, summary, overview, and section outline for every book

## Project structure

- `src/data/books/*.ts` — the Scripture text (one file per book, keyed by chapter → verse array)
- `src/data/book-intros.ts` — the study-note introductions
- `src/data/bible-data.ts` — the combined book index
- `src/constants.ts` — book metadata (names, chapter counts, colours, groups)
- `src/App.tsx` — the React UI

## Run locally

**Prerequisites:** Node.js

```bash
npm install
npm run dev
```

To build for production:

```bash
npm run build
```

## Note on the text

The Scripture text is reproduced faithfully from the source, including its spelling and punctuation. A few verses whose numbers are omitted in the source edition have been handled as follows:

- **Tich Joote (Acts) 2:11** and **7:29** — the verse text is present but its number was missing; the text has been split at the correct boundary.
- **Mariko (Mark) 11:26** — this verse is not printed in this edition (a known textual variant); it is left blank so the remaining verse numbers stay aligned with standard references.
