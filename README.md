# Fichas de Ryan

Ryan's Spanish flashcards phone app (offline web app, hosted on GitHub Pages).

- `index.html`: the whole app. Progress lives on the phone, keyed by word id, never by sentence.
- `words.json`: the word list in master-list order (`n`). Fixed per word: `id`, `front`, `back`, `notes`. Rotated every Sunday: `example`/`exampleEn` (word card), `practice`/`practiceEn` ("use it" sentence card), and one spare each in `exAlts`/`prAlts` (lists of `[spanish, english]`; Ryan chose 1 spare per week) that the app's "Otra frase ↻" button flips through. Optional `deck` (e.g. `"fight-club"`) puts a word in a book deck; the top-level `decks` list (`[{id, name}]`) names those decks and the app shows each as its own section on the home screen (flip-through, like the weekly decks). Words still appear in Repaso diario as usual. The Fight Club deck holds only words #142-172 (chapters 11-12). Do NOT add `deck` to any other word, including new Fight Club words, unless Ryan asks; the deck is always set from words.json, so removing it here removes it in the app. Bump `version` (YYYY-MM-DD) on every change so phones pick it up.
- `sentences-history.json`: every sentence already used, per word id, so new ones never repeat.
- `sw.js`: offline cache. Bump the `CACHE` name when `index.html` changes.

Never change a word's `id`: that is what links it to Ryan's progress.
