# PesuLanguages

Language packs for Pesu Keyboard: the letters keyboards and word lists that the app downloads
when you choose a language in Settings → Keyboard languages. Tamil and Hindi are built into Pesu.

- `index.json`: the list of packs the app reads first.
- `packs/<code>/<version>/`: one folder per pack version. A published version never changes;
  a new version gets a new folder. Version 1 of Marathi, Gujarati and Malayalam is for
  Pesu 1.0.80; the newer versions need Pesu 1.0.81 or later.

| Pack | Letters keyboard | Words for English letters | Word suggestions |
|------|------------------|---------------------------|------------------|
| Marathi (mr) | yes | yes (from 2) | yes (from 2) |
| Gujarati (gu) | yes | yes (from 2) | yes (from 2) |
| Malayalam (ml) | yes | yes (from 2) | yes |
| Telugu (te) | yes | yes | yes |
| Kannada (kn) | yes | yes | yes |

## Licences
- Keyboard layouts and letter rules (`layout.json`, `letters.json`, `keys.json`, `manifest.json`):
  BYK · All Rights Reserved. For permission to reuse them, write to bkar.dev@gmail.com.
- Word lists (`words.tsv.gz`, and `words.tsv` in Malayalam 1): each pack's `LICENCE-*.txt`
  names the sources and licences.
  - Transliteration data (all five languages, from version 2 / Telugu 1 / Kannada 1): AI4Bharat Aksharantar,
    CC BY 4.0 and CC0 1.0 (`LICENCE-transliteration.txt`, `ATTRIBUTION-transliteration.txt`,
    `README-transliteration.txt`).
  - Telugu and Malayalam word counts: CC BY-SA 4.0 (Telugu Wikipedia, FrequencyWords by
    Hermit Dave), so those two word lists are CC BY-SA 4.0.
