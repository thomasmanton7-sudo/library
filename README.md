# The Puritan Library

Free EPUB editions of Puritan and Reformed works, read online or downloaded.

## Adding a book

1. Make a folder in `books/` with a short name, e.g. `books/gillespie-assurance/`.
2. Put the EPUB in it as `book.epub` and the cover as `cover.jpg` (5:8 shape, about 600 × 960).
3. Add an entry to `books.json`:

```json
{
  "slug": "gillespie-assurance",
  "title": "Of Assurance by Marks of Grace",
  "author": "George Gillespie",
  "year": "1649",
  "series": "A Treatise of Miscellany Questions, ch. 21",
  "description": "One or two sentences about the book.",
  "added": "2026-12-08"
}
```

The `slug` must match the folder name. Only public-domain texts belong here.
