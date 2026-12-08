# Tamizdat from memory / Тамиздат по памяти

A memory (pairs) game for Tamizdat Review: match the covers of tamizdat books before time runs out. Bilingual (Russian / English), one self-contained `index.html` meant to be embedded on [tamizdatproject.org](https://tamizdatproject.org).

Run locally:

```bash
python3 -m http.server 8765
```

then open http://localhost:8765.

- Settings (levels, time limits, preview length, card back, archive link) are at the top of `index.html`.
- Book data and descriptions: the `BOOKS` block in `index.html`; a full editable copy with the archive's records is in `tamizdat_memory_books.csv`.
- Status, decisions and the to-do list: [memory.md](memory.md).

The Excelsior font file is licensed and not included; the game loads fonts from tamizdatproject.org.
