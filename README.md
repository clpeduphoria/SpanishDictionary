# Diccionario

A free, ad-free Spanish dictionary for students. Runs entirely in the browser — no server, no accounts, no tracking.

- Type a Spanish word, get definitions **in Spanish** (from Wikcionario, es.wiktionary.org) or **in English** (from Wiktionary) — students switch with the Español / English toggle, and the site remembers their choice. Spanish is the default.
- If a word has no Spanish definition yet, the English one is shown instead.
- Every linked word inside a Spanish definition is clickable.
- **School-safe:** profanity is blocked, and meanings that Wiktionary labels vulgar, slang, derogatory or offensive are removed (in both languages). Ordinary words that happen to have a vulgar slang meaning (e.g. *concha*, *pollo*) still show their normal meanings.
- Fixes missing accents (`cancion` → `canción`, `nino` → `niño`) and typos (`escuala` → `escuela`).
- Conjugated forms link back to the base verb (`comí` → *comer*).
- Buttons for á é í ó ú ñ ü, handy on Chromebooks.
- Shareable links: `.../#mariposa` opens straight to that word.

## Put it online with GitHub Pages (free)

1. Sign in at github.com → **New repository** → name it (e.g. `diccionario`) → **Public** → Create.
2. On the new repo page, click **uploading an existing file**, drag in `index.html`, `words.txt` and this README, then **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)** → Save.
4. Wait a minute or two. The site will be at `https://YOUR-USERNAME.github.io/diccionario/`.

## Files

- `index.html` — the whole site (layout, styles, code). To make English the default instead of Spanish, change `let LANG = 'es';` to `let LANG = 'en';`.
- `words.txt` — ~184,000 Spanish words used for spelling correction (any word can be looked up; this list only powers the "did you mean"). Built from the FrequencyWords project (hermitdave/FrequencyWords, CC BY-SA 4.0), keeping only words the LibreOffice Spanish spell-checker accepts (es_ES Hunspell dictionary, GPL/LGPL/MPL), plus its dictionary headwords for advanced vocabulary.
- To block another word, add it to the `BLOCK` list near the top of the script in `index.html`.

## Notes

- Needs internet access to `es.wiktionary.org` and `en.wiktionary.org`. If the school's filter blocks them, ask IT to allow both.
- The filters rely on Wiktionary's own usage labels. They catch the vast majority of vulgar meanings, but Wiktionary is community-edited, so an unlabeled one could occasionally slip through.
