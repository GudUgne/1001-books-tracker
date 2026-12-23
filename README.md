# 1001 Books tracker

A personal reading tracker for *1001 Books You Must Read Before You Die*, with the lists from every edition merged into 1,318 books.

It is a plain web page with no build step: `index.html` is the whole site and `books.json` is the book list. To try it locally, run `python3 -m http.server` in this folder and open http://localhost:8000.

## Your progress

Ticks, dates, languages and notes are saved only in the browser you use. They are never sent anywhere or stored in this repository. Use "Download backup" at the bottom of the page to keep a copy, and "Restore from a file" to load it in another browser.

## Where the list comes from

- Titles, authors and editions: [temporal-communities/1001-books](https://github.com/temporal-communities/1001-books) (CC0)
- Page counts: [Open Library](https://openlibrary.org) where available; the rest are marked as estimates
- Lithuanian titles: the [National Library of Lithuania](https://ibiblioteka.lt) catalogue
- Genres, publication years and estimated page counts were filled in by Claude, so expect a few to be off

Each row in `books.json` holds: id, title, author, sort name, other title, year, edition flags, pages, page estimate flag, genre letters, countries, Lithuanian title.
