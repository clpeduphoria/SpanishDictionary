# Diccionario

A free, ad-free Spanish → English dictionary for students. Runs entirely in the browser — no server, no accounts, no tracking.

- Type a Spanish word, get English definitions (from Wiktionary, CC BY-SA 4.0).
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

- `index.html` — the whole site (layout, styles, code).
- `words.txt` — ~49,500 common Spanish words, used only for spelling suggestions. Derived from the FrequencyWords project (hermitdave/FrequencyWords, OpenSubtitles 2018 data, CC BY-SA 4.0).

## Notes

- Needs internet access to `en.wiktionary.org`. If the school's filter blocks it, ask IT to allow that domain.
- Definitions come from Wiktionary as written, which includes slang and vulgar senses of some words, like any full dictionary.
