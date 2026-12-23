# PesuLanguages

Language packs for Pesu Keyboard: the letters keyboards (and word lists where there is one) that
the app downloads when you choose a language in Settings → Languages.

- `index.json`: the list of packs the app reads first.
- `packs/<code>/<version>/`: one folder per pack version. A published version never changes;
  a new version gets a new folder.

| Pack | Letters keyboard | Word suggestions |
|------|------------------|------------------|
| Marathi (mr) | yes | not yet |
| Gujarati (gu) | yes | not yet |
| Malayalam (ml) | yes | yes |

## Licences
- Keyboard layouts and letter rules (`layout.json`, `letters.json`, `keys.json`, `manifest.json`):
  BYK · All Rights Reserved. For permission to reuse them, write to bkar.dev@gmail.com.
- Word lists (`words.tsv`): each pack's `LICENCE-words.txt` names the source and licence.
  The Malayalam word list is CC BY-SA 4.0 (from FrequencyWords by Hermit Dave).
