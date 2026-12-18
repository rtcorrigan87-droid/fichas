# Fichas de Ryan

Ryan's Spanish flashcards phone app (offline web app, hosted on GitHub Pages).

- `index.html`: the whole app. Progress lives on the phone, keyed by word id, never by sentence.
- `words.json`: the word list in master-list order (`n`). Fixed per word: `id`, `front`, `back`, `notes`. Sentences: `example`/`exampleEn` (word card), `practice`/`practiceEn` ("use it" sentence card), and 5 spares each in `exAlts`/`prAlts` (lists of `[spanish, english]`), so every card has 6 sentences that the app's "Otra frase ↻" button flips through. There is no weekly rotation any more (Ryan cancelled it on 2026-12-03): sentences stay fixed unless he asks. New words get the same: an example, a practice sentence and 5 spares of each. Optional `deck` (e.g. `"fight-club"`) puts a word in a book deck; the top-level `decks` list (`[{id, name}]`) names those decks and the app shows each as its own section on the home screen (flip-through, like the weekly decks). Words still appear in Repaso diario as usual. The Fight Club deck holds only words #142-172 (chapters 11-12). Do NOT add `deck` to any other word, including new Fight Club words, unless Ryan asks; the deck is always set from words.json, so removing it here removes it in the app. Bump `version` (YYYY-MM-DD) on every change so phones pick it up.
- `sentences-history.json`: every sentence already used, per word id, so new ones never repeat.
- `sw.js`: offline cache. Bump the `CACHE` name when `index.html` changes.

Never change a word's `id`: that is what links it to Ryan's progress.

- `weekAdds` (optional, in words.json): `[{key, deck, after, ids}]` puts words into a weekly deck that lives on Ryan's phone (matched by deck name), right after the word id in `after` if it's in the deck, otherwise at the end. Each `key` runs once per phone, so use a new key for each request.

**Language on each side (Ryan, 2026-12-18):** `back` is also the front of the English→Spanish card, so it must be pure English, with no Spanish words at all (not "ascender a = to amount to" or "me mola = I like it"; write "(+ an amount) to amount to", "(works like gustar) to like something", "e.g. he went red"). `front` must be pure Spanish, with no English. Put Spanish examples in `notes`. The English side of every sentence must not contain the Spanish target word either.
