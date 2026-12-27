# Extracted proper nouns

Proper nouns extracted from the finished `../../en/` and `../../ja/`
translations by [`../proper_noun.py`](../proper_noun.py) on 2026-09-14: one
`.tsv` per canto, plus an aggregated `proper_noun.tsv` for each language.

## `ja/` no longer matches the current translation

On 2026-12-28 the Japanese spellings of proper nouns were unified with those
of [dante-la-el](https://github.com/7shi/dante-la-el), for example
オデュッセウス → ユリシーズ and ギリシャ → ギリシア. The change was made
directly in `../../ja/`, [`PROPER_NOUNS.tsv`](../../PROPER_NOUNS.tsv) and
[`ja/NAMES.md`](../../ja/NAMES.md). The files under `ja/` here were left as
they were extracted, so they still have the old spellings.

See `PROPER_NOUNS.tsv` and `ja/NAMES.md` for the current spellings. The files
under `en/` are not affected by this change.

Re-running `make proper-noun-ja` does not update the existing rows, because
the script skips every line that already has one. To extract the names again,
delete the per-canto files under `ja/` first.
