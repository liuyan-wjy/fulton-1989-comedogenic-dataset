# Fulton (1989) Table I Comedogenic Ratings Dataset (215 Entries)

Machine-readable CSV & JSON transcription of all **215** historical comedogenicity entries (200 single values + 15 published ranges) from **James E. Fulton Jr. (1989)**, *"Comedogenicity and irritancy of commonly used ingredients in skin care products"*, *Journal of the Society of Cosmetic Chemists* 40:321–333 (Table I, printed pages 324–326).

Built as an open, source-auditable companion dataset for **[Comedogenic Check](https://comedogeniccheck.com/)** — a free browser-local skincare & makeup INCI label analyzer.

## Files

- `data/fulton-1989-ratings.csv` — Flat CSV with columns `ingredient_name`, `comedogenic_rating_fulton_1989`, `is_range`, `inci_aliases`, `source_page`.
- `data/fulton-1989-ratings.json` — Structured JSON with alias arrays and primary-source metadata.
- `docs/index.html` — Static HTML reference table published via GitHub Pages.

## Why This Transcription Avoids Common Skincare Chart Errors

1. **Ranges stay intact (15 entries)**: Ingredients carrying Fulton's raw-material-source asterisk (such as [Jojoba Oil `0–2`](https://comedogeniccheck.com/is-jojoba-oil-comedogenic), Beeswax `0–2`, Mineral Oil `0–2`, Tocopherol `0–3`) preserve their published range instead of being flattened to a single integer.
2. **Unassayed materials stay unrated**: Ingredients absent from Table I—including [Shea Butter (`Butyrospermum Parkii Butter`)](https://comedogeniccheck.com/is-shea-butter-comedogenic) and [Coconut Oil (`Cocos Nucifera Oil`)](https://comedogeniccheck.com/is-coconut-oil-comedogenic), where Fulton p. 325 specifically tested **Coconut Butter (4/5)**—are not assigned guessed numbers.
3. **Derivatives and refined samples stay separate**: [Olive Oil (2/5) vs. Refined Olive Oil (1/5)](https://comedogeniccheck.com/is-olive-oil-comedogenic), Jojoba Oil (0–2) vs. Sulfated Jojoba Oil (3/5), and [Cocoa Butter (4/5 comedogenicity vs. 0/5 irritation)](https://comedogeniccheck.com/is-cocoa-butter-comedogenic) remain distinct entries.

## Related Guides & Live Browser Tool

- **Free Browser INCI Checker & Two-Formula Comparison**: https://comedogeniccheck.com/
- **0–5 Comedogenic Scale Methodology & Limitations**: https://comedogeniccheck.com/comedogenic-scale
- **Searchable 215-Ingredient Index**: https://comedogeniccheck.com/comedogenic-ingredients-list

## Disclaimer & License

Historical rabbit-ear comedogenicity assays describe raw materials under laboratory test conditions (typically 10% in propylene glycol) and cannot predict individual human skin reactions to finished cosmetic formulations (see Draelos & DiNardo, 2006). Dataset schema & transcription released under the **MIT License**.
