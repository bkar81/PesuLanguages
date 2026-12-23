PESU — FOUR INDEPENDENT CLEANED TRANSLITERATION WORD LISTS

This package contains one complete cleaned word list per language, in two equivalent formats.
integration/<Language>_Pesu_Word_List.tsv: UTF-8, tab separated, header roman, native, rank. Use this file in Pesu.
provenance/<Language>_Transliteration_Cleaned.csv: UTF-8 with BOM, all the same rows and ranks, plus original sources and validation metadata.
This release does not split the word lists into high-confidence and lower-confidence subsets. All accepted pairs are present in both formats. Keep original source and attribution records with release documentation.

Character cleaning: NFC normalization (including legacy Malayalam chillu normalization); Roman lowercase ASCII single words; remove malformed or mixed-script words, repeated nonsense strings, incompatible adjacent vowel signs, impossible length ratios, Gujarati reviewed rejection list; deduplicate exact normalized Roman/native pairs.
Pair selection: manually collected Aksharantar pairs retained if they pass structural filters; mined IndicCorp pairs must be accepted by the language's Hunspell dictionary/affix rules and be within the dataset's score threshold (-0.35). No extra high-confidence cutoff is applied to the final exported list. Non-accepted mined native forms are excluded; many are valid rare/inflected words, so the list is not comprehensive. A few unchecked alternate spellings for independently curated common inputs were excluded. All retained alternatives remain in the list.
Rank: separately authored common seeds first, then manual pairs with spellcheck support, then manual pairs without spellcheck support, then mined pairs sorted by score. Original model log scores are not probabilities and are not APK-derived. Rank is per exact Roman input, not global frequency. Source_occurrences is the count of normalized source records contributing to a pair; not actual typing frequency.
Quality flags are metadata, not separate subsets. A native spellcheck is not proof of an accurate Roman/native pairing. Manual/native-unconfirmed entries can be legitimate names, loanwords, or inflections. Neither score nor spellcheck guarantees that every mapping is correct. No human linguist manually reviewed the complete lists. The prepared data is suitable for integration testing; test common, colloquial, inflected, and ambiguous forms before releasing. There may be other incorrect forms and omissions.

Integration: read UTF-8 TSV, skip first header, split lines by tab. Group or index by roman. Lowercase / NFC normalize user input. For an exact key, return native alternatives in ascending rank. A prefix lookup can autocomplete Roman keys. The data is a word dictionary, not a complete transliteration algorithm; use a generative fallback for unseen inputs. Use a disk-backed indexed store for large files rather than loading every row into RAM.
PRIMARY SOURCE AND ATTRIBUTION

AI4Bharat Aksharantar (2022), "Aksharantar: Towards Building Open Transliteration Tools for the Next Billion Users", Yash Madhani et al.
Dataset: https://huggingface.co/datasets/ai4bharat/Aksharantar
Dataset revision: e418c1fc928d9f5393af33268472cf20c1891be8
Official page: https://indicnlp.ai4bharat.org/aksharantar/
Paper: https://arxiv.org/abs/2205.03018
The dataset card states that manually collected data uses CC BY and mined data packaging uses CC0. It expressly disclaims ownership of the underlying source texts. Preserve attribution, the per-row provenance tags, and review specific upstream rights before distributing.
CC BY 4.0: https://creativecommons.org/licenses/by/4.0/
CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/
Source tags retained here: AK-Freq, AK-NEI, AK-NEF, AK-Uni/AK-UNI and IndicCorp. Samanantar provenance is excluded conservatively because the Samanantar corpus itself is labelled CC BY-NC 4.0 (https://huggingface.co/datasets/ai4bharat/samanantar). Dakshina, Wikidata and Existing source tags are excluded from this main package. No APK-derived data, proprietary transliteration model, or APK score/rank was used. A small independent assistant-curated everyday vocabulary (Pesu_independent_common_seed) is also included, with priority rank and source tag; all seeds tested for rank 1.
Spell-check sources used only as validators; their dictionary files are not included in this deliverable:
Gujarati: https://github.com/kartikm/gu-wordlist
Marathi: https://github.com/LibreOffice/dictionaries/tree/master/mr_IN
Malayalam: https://github.com/deepin-community/hunspell-ml
Telugu: https://github.com/LibreOffice/dictionaries/tree/master/te_IN
