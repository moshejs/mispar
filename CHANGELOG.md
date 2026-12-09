# Changelog

All notable changes to this package are recorded here. Versions follow [semantic versioning](https://semver.org).

## 1.2.0 — 2026-12-08

### Added
- Six methods, for 19 in total:
  - `kolel` — the standard total plus one per word.
  - `musafi` — the standard total plus one per letter.
  - `neelam` — the hidden value: each letter's spelled-out name minus the letter itself. Uses the same `spellings` overrides as `milui`.
  - `achbi`, `atbach`, `ayak-bakar` — the value after each cipher.
- `achbi(text)`, `atbach(text)` and `ayakBakar(text)` string transforms.
- `siduriFinals: "extended"` option, which numbers the finals ך ם ן ף ץ as 23–27 under `siduri`.
- `exactThousands: "alafim"` option on `hebrewNumeral`, which writes an exact multiple of 1000 as `ה׳ אלפים`. `parseHebrewNumeral` reads a numeral followed by אלפים as that many thousands, so every number from 1 to 999,999 now round-trips.
- CI on GitHub Actions: typecheck, tests and build on Node 18, 20 and 22.
- This changelog.

### Changed
- The README and package description say "19 classical methods" instead of "all the classical methods".
- `letterValues` throws `RangeError` for `kolel`, as it already does for `katan-mispari`.

### Unchanged
- Every 1.1.0 result is the same. `hebrewNumeral(5000)` still returns `ה׳` unless `exactThousands` is set.

## 1.1.0 — 2026-10-10

### Added
- Hebrew numerals: `hebrewNumeral` and `parseHebrewNumeral`.
- Partial `spellings` overrides for `milui`; letters not listed keep the defaults. Niqqud in a spelling is ignored, and a spelling that is not Hebrew letters throws `RangeError`.
- NFKD normalization, so presentation forms and the Yiddish ligatures count as plain letters.
- Argument validation in every function: an unknown method throws `RangeError`, a non-string input throws `TypeError`.

### Fixed
- Maqaf, paseq, sof pasuq and other punctuation now separate words instead of being stripped as marks. This changes `boneeh`, `haakhor` and the cipher string transforms for text containing them.
- `boneeh` restarts its running total at each word, so a phrase's value is the sum of its words' values. **Results for multi-word input differ from 1.0.0.**
- Invisible formatting characters (RLM/LRM, ZWJ/ZWNJ) no longer throw in strict mode.
- `exports` now has nested `import`/`require` conditions, so CommonJS consumers get `index.d.cts`.

## 1.0.0

- First release: 13 gematria methods, the `atbash` and `albam` string transforms, `letterValues`, `METHODS` and `MILUI_SPELLINGS`.
